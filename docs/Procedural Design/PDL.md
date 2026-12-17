The SipTrack System is a centralized web_based cafe management system built for Caffeine and Calories by Gastro SCholar to replace manual paper stock ledgers, basic POS logging, and separate sales spreadsheets. It connects three main roles which are Cafe Employee, Cafe Admin, and Cafe Owner. They are able to share one database so that daily counter orders, raw ingredient inventory, supplier restocking, and financial reports stay synchronized in real-time.
Instead of calculating stock manually at the end of the day, SipTrack automatically checks and reserves raw ingredients the moment an employee keys in a customer’s drink order. Once payment is completed, the system deducts the ingredients from inventory, triggers low-stock alerts when supplies run low, and compiles daily sales and monthly profit and loss reports for management.

Order Management and Payment
Verify Stock
Process 1.1, and 1.2
PROCEDURE VerifyAndReserveOrder (IN orderDetails, IN userID, OUT reservationStatus)
    DECLARE staffRole AS STRING
    DECLARE itemPrices, addOnDetails AS LIST
    DECLARE orderID AS STRING
    DECLARE recipeReqs, currentStock AS DOUBLE

    START
        // Process 1.1: Receive and Validate Order
        READ staffSession, staffRole FROM DS1_USER, DS2_ROLE WHERE userID = userID
        READ itemPrices, addOnDetails FROM DS7_MENU_ITEM, DS5_ADD_ON FOR orderDetails

        INSERT INTO DS3_ORDER (orderDetails, orderStatus) VALUES (orderDetails, "Pending")
        SET orderID = LAST_INSERT_ID()
        INSERT INTO DS4_ORDER_ITEM (orderID, orderDetails.items)
        INSERT INTO DS6_ORDER_ITEM_ADD_ON (orderID, orderDetails.addOns)

        // Process 1.2: Manage Stock Reservation
        READ recipeReqs FROM DS8_RECIPE WHERE menuItemID IN orderDetails.items
        READ currentStock FROM DS9_INGREDIENT WHERE ingredientID IN recipeReqs

        IF currentStock >= recipeReqs THEN
            INSERT INTO DS10_STOCK_RESERVATION (orderID, recipeReqs, reservationStatus)
                VALUES (orderID, recipeReqs, "Reserved")
            UPDATE DS9_INGREDIENT SET reservedQty = reservedQty + recipeReqs
            UPDATE DS3_ORDER SET orderStatus = "Reserved"
            SET reservationStatus = "Stock reserved"
            RETURN reservationStatus
        ELSE
            SET reservationStatus = "Insufficient stock warning"
            DISPLAY reservationStatus TO CafeEmployee
            RETURN reservationStatus
        ENDIF
    END
ENDPROCEDURE
Manage Payment
Process 1.3, 1.4, and 1.5
PROCEDURE ProcessOrderPayment (IN orderID, IN purchasedDetails, IN paymentDetails, OUT receipt)
    DECLARE orderTotal, changeGiven AS DOUBLE

    START
        // Process 1.3: Calculate Order Total
        SET orderTotal = SUM(purchasedDetails.unitPrice * purchasedDetails.quantity) + SUM(purchasedDetails.addOnPrice)
        UPDATE DS3_ORDER SET orderAmount = orderTotal WHERE orderID = orderID

        // Process 1.4: Process Payment Transaction
        IF paymentDetails.amountPaid >= orderTotal THEN
            IF paymentDetails.method == "Cash" THEN
                SET changeGiven = paymentDetails.amountPaid - orderTotal
            ELSE
                SET changeGiven = 0.00
            ENDIF

            INSERT INTO DS11_PAYMENT (orderID, paymentMethod, amountPaid, changeGiven)
                VALUES (orderID, paymentDetails.method, paymentDetails.amountPaid, changeGiven)

            // Process 1.5: Generate Order Record and Receipt
            SET receipt = FORMAT_RECEIPT(orderID, purchasedDetails, orderTotal, paymentDetails, changeGiven)
            DISPLAY receipt TO CafeEmployee
            CALL UpdateOrderStatus(orderID, "Completed")
        ELSE
            DISPLAY "Payment rejected" TO CafeEmployee
        ENDIF
    END
ENDPROCEDURE
Update Order Status
Process 1.6
PROCEDURE UpdateOrderStatus (IN orderID, IN statusRequest)
    DECLARE currentStatus AS STRING
    DECLARE reservedAmount AS DOUBLE

    START
        READ currentStatus FROM DS3_ORDER WHERE orderID = orderID

        IF statusRequest == "Cancellation" THEN
            IF currentStatus IN ("Pending", "Reserved", "Paid") THEN
                UPDATE DS3_ORDER SET orderStatus = "Cancelled" WHERE orderID = orderID
                READ reservedAmount FROM DS10_STOCK_RESERVATION WHERE orderID = orderID
                UPDATE DS10_STOCK_RESERVATION SET reservationStatus = "Released" WHERE orderID = orderID
                UPDATE DS9_INGREDIENT SET reservedQty = reservedQty - reservedAmount
                DISPLAY "Status confirmation: Order Cancelled" TO CafeEmployee
            ELSE
                DISPLAY "Cancellation not allowed: Order already preparing" TO CafeEmployee
            ENDIF

        ELSE IF statusRequest == "Completed" THEN
            UPDATE DS3_ORDER SET orderStatus = "Completed" WHERE orderID = orderID
            CALL DeductStockAutomatically(orderID)
            DISPLAY "Status confirmation: Order Completed" TO CafeEmployee
        ENDIF
    END
ENDPROCEDURE
















Inventory and Menu Management
Deduct Stock Automatically
Process 2.1, and 2.2
PROCEDURE DeductStockAutomatically (IN completedOrderID)
    DECLARE recipeIngredients, addOnItems, reservedStock, totalDeduction AS DOUBLE

    START
        // Process 2.1: Deduct Stock Automatically
        READ recipeIngredients FROM DS8_RECIPE WHERE orderID = completedOrderID
        READ addOnItems FROM DS5_ADD_ON WHERE orderID = completedOrderID
        READ reservedStock FROM DS10_STOCK_RESERVATION WHERE orderID = completedOrderID

        SET totalDeduction = recipeIngredients + addOnItems

        // Process 2.2: Update Stock Levels
        UPDATE DS10_STOCK_RESERVATION SET reservationStatus = "Committed" WHERE orderID = completedOrderID
        UPDATE DS9_INGREDIENT
            SET remainingQty = remainingQty - totalDeduction,
                reservedQty = reservedQty - reservedStock

        CALL CheckLowStockAndGeneratePO()
    END
ENDPROCEDURE
Manage Stock and Menu Information
Process 2.3
PROCEDURE MaintainStockAndMenuData (IN stockData, IN menuData, IN recipeData, IN addOnData)
    DECLARE isValid AS BOOLEAN

    START
        SET isValid = VALIDATE_FIELDS(stockData, menuData, recipeData, addOnData)

        IF isValid == TRUE THEN
            SAVE OR UPDATE stockData INTO DS9_INGREDIENT
            SAVE OR UPDATE recipeData INTO DS8_RECIPE
            SAVE OR UPDATE addOnData INTO DS5_ADD_ON
            SAVE OR UPDATE menuData INTO DS7_MENU_ITEM
            DISPLAY "Update confirmation" TO CafeAdmin
        ELSE
            DISPLAY "Validation error" TO CafeAdmin
        ENDIF
    END
ENDPROCEDURE









Notification and Purchase Order
Low-Stock Alert and Purchase Order
Process 3.1, and 3.2
PROCEDURE CheckLowStockAndGeneratePO ()
    DECLARE ingredientList AS LIST
    DECLARE lowStockList AS LIST
    DECLARE availableStock AS DOUBLE
    DECLARE supplierValid AS BOOLEAN
    DECLARE approvalDecision AS STRING

    START
        // Process 3.1: Generate Low-Stock Alert
        READ ingredientList FROM DS9_INGREDIENT
        SET lowStockList = EMPTY

        FOR EACH item IN ingredientList DO
            SET availableStock = item.remainingQty - item.reservedQty
            IF availableStock <= item.safetyThreshold THEN
                ADD item TO lowStockList
            ENDIF
        ENDFOR

        IF lowStockList IS NOT EMPTY THEN
            SEND "Low-stock alert notification" TO CafeAdmin

            // Process 3.2: Generate Purchase Order
            FOR EACH lowItem IN lowStockList DO
                READ supplierValid FROM DS12_SUPPLIER WHERE supplierID = lowItem.supplierID
                IF supplierValid == TRUE THEN
                    SEND purchaseOrderDetails TO CafeAdmin
                    INPUT approvalDecision FROM CafeAdmin

                    IF approvalDecision == "Approved" THEN
                        INSERT INTO DS13_PURCHASE_ORDER (supplierID, poStatus) VALUES (lowItem.supplierID, "Approved")
                        INSERT INTO DS14_PO_ITEM (poID, ingredientID, qtyOrdered) VALUES (LAST_INSERT_ID(), lowItem.ingredientID, lowItem.reorderQty)
                    ELSE
                        INSERT INTO DS13_PURCHASE_ORDER (supplierID, poStatus) VALUES (lowItem.supplierID, "Rejected")
                    ENDIF
                ENDIF
            ENDFOR
        ELSE
            // Stock sufficient: no alert generated
        ENDIF
    END
ENDPROCEDURE
Receive Delivery
Process 3.3
PROCEDURE ReceiveSupplierDelivery (IN poID, IN deliveryDetails)
    DECLARE orderedItems AS LIST
    DECLARE newAvgCost AS DOUBLE

    BEGIN
        READ orderedItems FROM DS14_PO_ITEM WHERE poID = poID

        FOR EACH item IN deliveryDetails DO
            UPDATE DS14_PO_ITEM
                SET qtyReceived = item.qtyReceived, unitCost = item.unitCost
                WHERE poID = poID AND ingredientID = item.ingredientID

            READ currentQty, currentAvgCost FROM DS9_INGREDIENT WHERE ingredientID = item.ingredientID
            SET newAvgCost = ((currentQty * currentAvgCost) + (item.qtyReceived * item.unitCost)) / (currentQty + item.qtyReceived)

            UPDATE DS9_INGREDIENT
                SET remainingQty = currentQty + item.qtyReceived, avgUnitCost = newAvgCost
                WHERE ingredientID = item.ingredientID
        ENDFOR

        UPDATE DS13_PURCHASE_ORDER
            SET poStatus = "Received", receivedDate = NOW(), invoiceRef = deliveryDetails.invoiceRef
            WHERE poID = poID
    END
ENDPROCEDURE









Financial Reporting
Manage Financial Report
Process 4.1, 4.2, and 4.3
PROCEDURE ManageFinancialReport (IN userID, IN reportAction, IN dateRange, IN exportFormat)
    DECLARE salesLog, paymentData, restockData AS LIST
    DECLARE dailyRevenue, totalExpenses, netProfit, profitMargin AS DOUBLE

    BEGIN
        // Process 4.1: Generate Daily Operational Report (Admin or Owner)
        IF reportAction == "Daily Report" THEN
            READ salesLog FROM DS3_ORDER WHERE orderDate BETWEEN dateRange.start AND dateRange.end
            SET dailyRevenue = SUM(salesLog.orderAmount)
            DISPLAY dailyRevenue, salesLog TO User
            INSERT INTO DS15_AUDIT_LOG (userID, actionType, affectedData, logTimestamp)
                VALUES (userID, "Generate Daily Report", dateRange, NOW())

        // Process 4.2: Generate Monthly Financial Report (Owner Only)
        ELSE IF reportAction == "Monthly Report" THEN
            READ paymentData FROM DS11_PAYMENT WHERE paymentDate BETWEEN dateRange.start AND dateRange.end
            READ restockData FROM DS13_PURCHASE_ORDER, DS14_PO_ITEM WHERE poStatus = "Received"
            SET dailyRevenue = SUM(paymentData.amountPaid - paymentData.changeGiven)
            SET totalExpenses = SUM(restockData.qtyReceived * restockData.unitCost)
            SET netProfit = dailyRevenue - totalExpenses
            SET profitMargin = (netProfit / dailyRevenue) * 100

            DISPLAY dailyRevenue, totalExpenses, netProfit, profitMargin TO CafeOwner
            INSERT INTO DS15_AUDIT_LOG (userID, actionType, affectedData, logTimestamp)
                VALUES (userID, "Generate Monthly Report", dateRange, NOW())

        // Process 4.3: Export Audit-Ready Summaries (Owner Only)
        ELSE IF reportAction == "Export" THEN
            GENERATE filteredDataSheets FROM profitMargin, netProfit IN FORMAT exportFormat
            DOWNLOAD filteredDataSheets TO CafeOwner
            INSERT INTO DS15_AUDIT_LOG (userID, actionType, affectedData, logTimestamp)
                VALUES (userID, "Export Audit Summary", exportFormat, NOW())
        ENDIF
    END
ENDPROCEDURE









