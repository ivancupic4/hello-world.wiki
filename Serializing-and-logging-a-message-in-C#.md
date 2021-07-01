```
JavaScriptSerializer jsSerializer = new JavaScriptSerializer();

string message = "Ušli smo u GetProracunskiKorisnikPlan, te predani objekt PlanMainDTO izgleda ovako: " + jsSerializer.Serialize(res);
Exception dbLog = new Exception(message);

LogRepository.LogException(dbLog);