```
JavaScriptSerializer jsSerializer = new JavaScriptSerializer();

string message = "Entered method GetAccountingPlan, and passed object AccountingPlanDTO is: " + jsSerializer.Serialize(res);
Exception dbLog = new Exception(message);

_logRepository.LogException(dbLog);