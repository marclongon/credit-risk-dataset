# In development

* Loan terms randomly generated (considering 1 to 20)
	* With loan terms was possible to create a pricing model, which gives the possibility to explore efficient ways to improve spread and also quantify funding and interest rates alignment
* Default days randomly generated (considering loan_status == 1 and range 1 to 240)
	* This provided data for a fictional over 90 index and also stop accrual projections
* Risk Groups created considering predicted probability of default, arbitrarly categorized.
	* The probability of default was also factored in to create an initial proxy for ECL (Expected Credit Loss), which will be updated with a LGD proxy for realiable estimates