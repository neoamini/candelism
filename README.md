//+------------------------------------------------------------------+
//|                                           CandleRangeStrategy.mq5 |
//|                                                                    |
//+------------------------------------------------------------------+
#property copyright "Your Name"
#property version   "1.00"
#property strict

// Input Parameters
input double TradePercent = 5.0;          // درصد حساب برای هر معامله (5%)
input int MinPointDifference = 20;        // حداقل اختلاف پوینت برای ورود
input int ATR_Period = 14;                // دوره ATR
input int RSI_Period = 14;                // دوره RSI
input double RSI_Buy_Level = 40;          // سطح خرید RSI (زیر این عدد)
input double RSI_Sell_Level = 60;         // سطح فروش RSI (بالای این عدد)
input double ActivationPips = 10;        // فعال‌سازی Trailing بعد از سود (پیپ)
input double TrailingDistancePips = 5;   // فاصله Trailing Stop از قیمت (پیپ)
input int MagicNumber = 123456;           // شماره منحصر به فرد EA
input string TradeComment = "CandleRange"; // کامنت معاملات

// Global Variables
int atrHandle;
int rsiHandle;
double atrBuffer[];
double rsiBuffer[];
datetime lastBarTime = 0;

//+------------------------------------------------------------------+
//| Expert initialization function                                     |
//+------------------------------------------------------------------+
int OnInit()
{
   // ایجاد هندل ATR
   atrHandle = iATR(_Symbol, _Period, ATR_Period);
   
   if(atrHandle == INVALID_HANDLE)
   {
      Print("خطا در ایجاد اندیکاتور ATR");
      return(INIT_FAILED);
   }
   
   // ایجاد هندل RSI
   rsiHandle = iRSI(_Symbol, _Period, RSI_Period, PRICE_CLOSE);
   
   if(rsiHandle == INVALID_HANDLE)
   {
      Print("خطا در ایجاد اندیکاتور RSI");
      return(INIT_FAILED);
   }
   
   ArraySetAsSeries(atrBuffer, true);
   ArraySetAsSeries(rsiBuffer, true);
   
   Print("استراتژی با موفقیت راه‌اندازی شد");
   return(INIT_SUCCEEDED);
}

//+------------------------------------------------------------------+
//| Expert deinitialization function                                   |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   if(atrHandle != INVALID_HANDLE)
      IndicatorRelease(atrHandle);
   if(rsiHandle != INVALID_HANDLE)
      IndicatorRelease(rsiHandle);
}

//+------------------------------------------------------------------+
//| Expert tick function                                               |
//+------------------------------------------------------------------+
void OnTick()
{
   // مدیریت Trailing Stop برای معاملات باز
   ManageTrailingStop();
   
   // بررسی کندل جدید برای ورود به معامله جدید
   if(!IsNewBar())
      return;
   
   // بررسی اینکه معامله باز نداریم
   if(PositionsTotal() > 0)
      return;
   
   // دریافت مقدار ATR
   if(CopyBuffer(atrHandle, 0, 0, 2, atrBuffer) < 2)
   {
      Print("خطا در دریافت ATR");
      return;
   }
   
   double currentATR = atrBuffer[0];
   
   // دریافت مقدار RSI
   if(CopyBuffer(rsiHandle, 0, 0, 2, rsiBuffer) < 2)
   {
      Print("خطا در دریافت RSI");
      return;
   }
   
   double currentRSI = rsiBuffer[0];
   
   // بررسی شرط RSI
   bool canBuy = (currentRSI < RSI_Buy_Level);   // زیر 40 = خرید
   bool canSell = (currentRSI > RSI_Sell_Level); // بالای 60 = فروش
   
   if(!canBuy && !canSell)
   {
      Print("RSI در محدوده خنثی است: ", currentRSI, " - معامله انجام نمی‌شود");
      return;
   }
   
   // دریافت اطلاعات کندل مرجع (کندل بسته شده قبلی)
   MqlRates rates[];
   ArraySetAsSeries(rates, true);
   
   if(CopyRates(_Symbol, _Period, 0, 3, rates) < 3)
   {
      Print("خطا در دریافت اطلاعات کندل");
      return;
   }
   
   // کندل مرجع = کندل index 1 (کندل بسته شده قبلی)
   double refClose = rates[1].close;
   double refHigh = rates[1].high;
   double refLow = rates[1].low;
   
   // محاسبه فاصله‌ها
   double D1 = MathAbs(refClose - refHigh);  // فاصله تا High
   double D2 = MathAbs(refClose - refLow);   // فاصله تا Low
   
   // تبدیل به پوینت
   double pointSize = _Point;
   double D1_points = D1 / pointSize;
   double D2_points = D2 / pointSize;
   
   // بررسی شرط ورود
   double difference = MathAbs(D1_points - D2_points);
   
   if(difference <= MinPointDifference)
   {
      Print("اختلاف کافی نیست: ", difference, " پوینت");
      return;
   }
   
   // تعیین جهت معامله
   bool isSell = (D1 < D2) && canSell;  // اگر فاصله تا High کمتر باشد + RSI > 60
   bool isBuy = (D2 < D1) && canBuy;    // اگر فاصله تا Low کمتر باشد + RSI < 40
   
   if(!isBuy && !isSell)
   {
      Print("شرایط RSI و کندل همخوانی ندارند");
      return;
   }
   
   // محاسبه SL
   double Dmin = MathMin(D1, D2);
   double SL = (2 * Dmin) + currentATR;
   
   // محاسبه حجم لات بر اساس 5٪ از حساب
   double lotSize = CalculateLotSizeByPercent();
   
   if(lotSize <= 0)
   {
      Print("خطا در محاسبه حجم لات");
      return;
   }
   
   // دریافت قیمت فعلی
   double currentPrice = isSell ? SymbolInfoDouble(_Symbol, SYMBOL_BID) : SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   
   // محاسبه سطح SL (بدون TP)
   double stopLossPrice;
   
   if(isSell)
   {
      stopLossPrice = currentPrice + SL;
      
      Print("سیگنال فروش - RSI: ", currentRSI, " D1: ", D1_points, " D2: ", D2_points, " اختلاف: ", difference, " لات: ", lotSize);
      OpenTrade(ORDER_TYPE_SELL, currentPrice, stopLossPrice, lotSize);
   }
   else if(isBuy)
   {
      stopLossPrice = currentPrice - SL;
      
      Print("سیگنال خرید - RSI: ", currentRSI, " D1: ", D1_points, " D2: ", D2_points, " اختلاف: ", difference, " لات: ", lotSize);
      OpenTrade(ORDER_TYPE_BUY, currentPrice, stopLossPrice, lotSize);
   }
}

//+------------------------------------------------------------------+
//| مدیریت Trailing Stop                                              |
//+------------------------------------------------------------------+
void ManageTrailingStop()
{
   double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
   int digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);
   
   // تبدیل پیپ به پوینت (برای جفت‌ارزهای 5 رقمی: 1 پیپ = 10 پوینت)
   double pipSize = (digits == 3 || digits == 5) ? 10 * point : point;
   
   double activationDistance = ActivationPips * pipSize;
   double trailingDistance = TrailingDistancePips * pipSize;
   
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket <= 0) continue;
      
      if(PositionGetString(POSITION_SYMBOL) != _Symbol) continue;
      if(PositionGetInteger(POSITION_MAGIC) != MagicNumber) continue;
      
      double positionOpenPrice = PositionGetDouble(POSITION_PRICE_OPEN);
      double currentSL = PositionGetDouble(POSITION_SL);
      long positionType = PositionGetInteger(POSITION_TYPE);
      
      double currentPrice, profitDistance, newSL;
      
      if(positionType == POSITION_TYPE_BUY)
      {
         currentPrice = SymbolInfoDouble(_Symbol, SYMBOL_BID);
         profitDistance = currentPrice - positionOpenPrice;
         
         // بررسی اینکه آیا به اندازه کافی سود داریم (10 پیپ)
         if(profitDistance >= activationDistance)
         {
            newSL = currentPrice - trailingDistance; // 5 پیپ زیر قیمت فعلی
            
            // فقط اگر SL جدید بهتر از قبلی باشد
            if(newSL > currentSL + point || currentSL == 0)
            {
               ModifyPosition(ticket, newSL);
            }
         }
      }
      else if(positionType == POSITION_TYPE_SELL)
      {
         currentPrice = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
         profitDistance = positionOpenPrice - currentPrice;
         
         // بررسی اینکه آیا به اندازه کافی سود داریم (10 پیپ)
         if(profitDistance >= activationDistance)
         {
            newSL = currentPrice + trailingDistance; // 5 پیپ بالای قیمت فعلی
            
            // فقط اگر SL جدید بهتر از قبلی باشد
            if((newSL < currentSL - point && currentSL > 0) || currentSL == 0)
            {
               ModifyPosition(ticket, newSL);
            }
         }
      }
   }
}

//+------------------------------------------------------------------+
//| ویرایش پوزیشن                                                     |
//+------------------------------------------------------------------+
void ModifyPosition(ulong ticket, double newSL)
{
   MqlTradeRequest request = {};
   MqlTradeResult result = {};
   
   request.action = TRADE_ACTION_SLTP;
   request.position = ticket;
   request.sl = NormalizeDouble(newSL, _Digits);
   request.tp = 0; // بدون TP
   
   if(!OrderSend(request, result))
   {
      Print("خطا در تغییر SL - Ticket: ", ticket, " Error: ", GetLastError());
   }
   else
   {
      Print("Trailing Stop به‌روزرسانی شد - Ticket: ", ticket, " New SL: ", newSL);
   }
}

//+------------------------------------------------------------------+
//| بررسی کندل جدید                                                  |
//+------------------------------------------------------------------+
bool IsNewBar()
{
   datetime currentBarTime = iTime(_Symbol, _Period, 0);
   
   if(currentBarTime != lastBarTime)
   {
      lastBarTime = currentBarTime;
      return true;
   }
   
   return false;
}

//+------------------------------------------------------------------+
//| محاسبه حجم لات بر اساس درصد حساب                                 |
//+------------------------------------------------------------------+
double CalculateLotSizeByPercent()
{
   // دریافت موجودی حساب
   double accountBalance = AccountInfoDouble(ACCOUNT_BALANCE);
   
   // محاسبه ارزش معامله (5% از حساب)
   double tradeValue = accountBalance * (TradePercent / 100.0);
   
   // دریافت اطلاعات سمبل
   double contractSize = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_CONTRACT_SIZE);
   double tickValue = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
   double tickSize = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
   double currentPrice = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   
   // محاسبه حجم لات
   double lotSize = tradeValue / (contractSize * currentPrice);
   
   // دریافت محدودیت‌های لات
   double minLot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
   double maxLot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
   double lotStep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);
   
   // نرمال‌سازی حجم لات
   lotSize = MathFloor(lotSize / lotStep) * lotStep;
   
   // اعمال محدودیت‌ها
   if(lotSize < minLot)
      lotSize = minLot;
   if(lotSize > maxLot)
      lotSize = maxLot;
   
   Print("محاسبه لات - موجودی: ", accountBalance, " ارزش معامله (5%): ", tradeValue, " لات: ", lotSize);
   
   return lotSize;
}

//+------------------------------------------------------------------+
//| محاسبه حجم لات بر اساس درصد ریسک (قدیمی - حذف شد)             |
//+------------------------------------------------------------------+


//+------------------------------------------------------------------+
//| باز کردن معامله                                                   |
//+------------------------------------------------------------------+
void OpenTrade(ENUM_ORDER_TYPE orderType, double price, double sl, double volume)
{
   MqlTradeRequest request = {};
   MqlTradeResult result = {};
   
   request.action = TRADE_ACTION_DEAL;
   request.symbol = _Symbol;
   request.volume = volume;
   request.type = orderType;
   request.price = price;
   request.sl = NormalizeDouble(sl, _Digits);
   request.tp = 0; // بدون TP - استفاده از Trailing Stop
   request.deviation = 10;
   request.magic = MagicNumber;
   request.comment = TradeComment;
   
   if(!OrderSend(request, result))
   {
      Print("خطا در ارسال سفارش: ", GetLastError());
      Print("کد خطا: ", result.retcode, " - ", result.comment);
   }
   else
   {
      Print("معامله با موفقیت باز شد - Ticket: ", result.order);
      Print("SL: ", sl, " Volume: ", volume, " (Trailing Stop فعال)");
   }
}

//+------------------------------------------------------------------+
