Most used functions are: 


UPDATE


X_Update_SQL(Table, "Column = VALUE,Column2 = VALUE2", "WHERE_COLUMN = WHERE_VALUE",,CLIENT_ID)

Example:
X_Update2_SQL("chaos_item_ids", "LOCATION = '" . LOCATION . "' ", "ID  = '"CHAOS_ID "'",,CLIENT_ID)
		
INSERT

X_Insert_v3_SQL(G_Insert_Table, PRINT:="",CLIENT_ID:="1", params*)

Example:
     X_Insert_v3_SQL("woocommerce_nijora_articles",,this.CLIENT_ID, "PARA1",PARA1,"PARA2",PARA2,"PARA3",PARA3)




SELECT

Result := X_Select_SQL("INVOICE_NO", "lev_shipping_identifier", "IDENTIFIER = '"Shipment_SEARCH_Edit1 "'",,,,,,CLIENT_ID)
	
One Value:
	Value := G_Value_SQL_Specific(Result, "1", "1")

Multible Value:
Loop, % Result.MaxIndex()
{

Value := G_Value_SQL_Specific(Result, A_INDEX, "1")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "2")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "3")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "4")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "5")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "6")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "7")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "8")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "9")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "10")
	Value := G_Value_SQL_Specific(Result, A_INDEX, "11")
}