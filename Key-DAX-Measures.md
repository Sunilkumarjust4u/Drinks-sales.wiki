-- Total Revenue
Total Revenue = SUMX(Sales, Sales[Units] * RELATED(Product[Retail Price]))

-- Total Cost
Total Cost = SUMX(Sales, Sales[Units] * RELATED(Product[Standard Cost]))

-- Gross Profit
Gross Profit = [Total Revenue] - [Total Cost]

-- Gross Profit MoM %
Gross Profit MoM % = 
VAR CurrentMonth = [Gross Profit]
VAR PrevMonth = CALCULATE([Gross Profit], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PrevMonth, PrevMonth)

-- Average Sales Per Day
AVG Sales per Day = 
AVERAGEX(
    VALUES(Sales[Date]), 
    CALCULATE([Total Revenue])
)

-- Gross Profit QoQ %
Gross Profit QoQ % = 
VAR CurrentQ = [Gross Profit]
VAR PrevQ = CALCULATE([Gross Profit], DATEADD('Calendar'[Date], -1, QUARTER))
RETURN DIVIDE(CurrentQ - PrevQ, PrevQ)
