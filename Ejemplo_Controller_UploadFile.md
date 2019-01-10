` [HttpPost]
        public ActionResult GuardarEvidencias(string folioNominacion)
        {
            logwriter.Write(this.GetType().Name + " ->" + MethodBase.GetCurrentMethod().Name + " Operación iniciada.", Category.Trace, Priority.Normal);

            try
            {
                HttpFileCollectionBase archivos = Request.Files;
                List<string> rutasRelativasArchivos = new List<string>();
                for (int i = 0; i < archivos.Count; i++)
                {
                    HttpPostedFileBase archivo = archivos[i];
                    var result = _bibliotecaService.GuardarPlantillaPropuesta(archivo, folioNominacion);
                    rutasRelativasArchivos.Add(result);
                }           
                logwriter.Write(this.GetType().Name + " ->" + MethodBase.GetCurrentMethod().Name + " Operación terminada.", Category.Trace, Priority.Normal);
                return Json(rutasRelativasArchivos, JsonRequestBehavior.AllowGet);

            }
            catch (Exception ex)
            {
                logwriter.Write(this.GetType().Name + " ->" + MethodBase.GetCurrentMethod().Name + " Ha ocurrido una excepción en el método.", Category.Trace, Priority.Highest);
                ExceptionPolicy.HandleException(ex, "Coreprocesses.HCUD.ServicesPolicy");
                throw;
            }

        }`