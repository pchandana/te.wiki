using System;
using System.Net;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
using System.Web.Http;
using Xsd Generated.Entities;//ex InboundDelivery 


namespace Protein.ShopFloor.API.Controllers
{
    [RoutePrefix("InboundDelivery")]
    public class InboundDeliveryController : ApiController
    {
        [HttpPost]
        public async Task<HttpResponseMessage> Save(InboundDelivery inboundDeliveryXml)
        {
           if (inboundDeliveryXml == null)
           {
                return Request.CreateResponse(HttpStatusCode.NoContent, Resources.InBoundXmlIsEmpty);
           }
           
            try
            {
                if (IsXml(this.Request.Content))
                {
                    //save raw xml posted
                    return Request.CreateResponse(HttpStatusCode.OK);
                }
                else return Request.CreateResponse(HttpStatusCode.NoContent, Resources.ContentTypeNotXml);
            }
            catch (Exception exception)
            {
                var errorMessage = $"Error from Process Order web api with exception {exception}";
                return Request.CreateErrorResponse(HttpStatusCode.InternalServerError, errorMessage);
               
            }

        }
        private static bool IsXml(HttpContent content)
        {
            if (content == null || content.Headers == null || content.Headers.ContentType == null)
            {
                return false;
            }
            MediaTypeHeaderValue contentType = content.Headers.ContentType;
            return
                 contentType.MediaType.Equals("text/xml", System.StringComparison.OrdinalIgnoreCase);
        }
    }
}