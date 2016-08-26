
declare @param as bit = 1;
SELECT TOP 1000 [Name]
      ,[approveddate]
  FROM [sample].[dbo].[deliveries]
 WHERE 1 = (case when (case when approveddate is null then @param end) = 0 then 1 
 when (case when approveddate is null or approveddate is not null then @param end) = 1 then 1
 else 0 end)


xsd ProcessOrder.xsd /c /nologo /f /n:Protein.ShopFloor.Shared.Common.Entities
config.Formatters.XmlFormatter.UseXmlSerializer
http://andypottsblog.blogspot.com/2014/03/posting-xml-to-webapi.html
 public async Task<HttpResponseMessage> ProcessOrderSave([FromBody]ProcessOrder xml)//(HttpRequestMessage request)//[FromBody]string processOrderXml)
 {
            if (request == null)
            {
                return Request.CreateResponse(HttpStatusCode.NoContent,Resources.ReceivedObjectWithNothing);
            }
            try
            {
				////string processOrderXml = request.Content.ReadAsStringAsync().Result;
                
                XDocument processOrderXmlDoc = XDocument.Parse(processOrderXml);
				processOrderXmlDoc.Schemas.Add("ProcessOrder.xsd");

				
                //Validate the XML document loaded into the DOM.
                processOrderXmlDoc.Validate(ValidationEventHandler);   
				
				// Uses the Deserialize method to restore the object's state 
				// with data from the XML document. */
				XmlSerializer serializer = new XmlSerializer(typeof(ProcessOrder));
				ProcessOrder processOrder;
				using (TextReader reader = new StringReader(processOrderXmlDoc))
				{
					if(serializer.CanDeserialize(reader))
				    {
						processOrder = (ProcessOrder)serializer.Deserialize(reader);
				    }
					
				}
                  //save process order				
				  
				  //save process order line items
				  
				  //return ok
                return Request.CreateResponse(HttpStatusCode.OK);
            }
			catch (XmlException exception)
			{
				var errorMessage = $"Error from web api with exception {exception}";
                return Request.CreateErrorResponse(HttpStatusCode.InternalServerError, errorMessage);
				Console.WriteLine("XmlException: {0}", ex.Message);
			}
			catch(XmlSchemaValidationException exception)
			{
				 var errorMessage = $"Error from web api with exception {exception}";
                return Request.CreateErrorResponse(HttpStatusCode.InternalServerError, errorMessage);
				Console.WriteLine("XmlSchemaValidationException: {0}", ex.Message);
			}
			catch (Exception exception)
			{
				 var errorMessage = $"Error from Process Order web api with exception {exception}";
                return Request.CreateErrorResponse(HttpStatusCode.InternalServerError, errorMessage);
				Console.WriteLine("Exception: {0}", ex.Message);
			}

 }
		
		static void ValidationEventHandler(object sender, System.Xml.Schema.ValidationEventArgs args)
		{
			if (args.Severity == XmlSeverityType.Warning)
				Console.Write("\nWARNING: ");
			else if (args.Severity == XmlSeverityType.Error)
				Console.Write("\nERROR: ");

			Console.WriteLine(args.Message);
		}

	
		private static bool IsXml(HttpContent content)
        {
            if (content == null || content.Headers == null || content.Headers.ContentType == null)
            {
                return false;
            }

            MediaTypeHeaderValue contentType = content.Headers.ContentType;
            return
                contentType.MediaType.Equals("application/xml", StringComparison.OrdinalIgnoreCase) ||
                contentType.MediaType.Equals("text/xml", StringComparison.OrdinalIgnoreCase);
        }