  public class SomeClass: ValidatableObject
    {

        [Key]
        [StringLength(10)]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(20)]
        public string Prop1{ get; set; }

        public bool Prop1{ get; set; }

        [Required]
        [StringLength(3)]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(3)]
        [RegularExpression(@"(DEL|ORI)", ErrorMessage = "Delivery Qualifier not supported.")]
        public string Prop1{ get; set; }

        public DateTime Prop1{ get; set; }

        [Required]
        [StringLength(17)]
        [RegularExpression(@"[0-9]*", ErrorMessage = "Vendor Number should be numeric.")]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(40)]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(40)]
        public string Prop1{ get; set; }

        [StringLength(40)]
        public string Prop1{ get; set;}

        [Required]
        [StringLength(40)]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(3)]
        [RegularExpression(@"[A-Za-z]*", ErrorMessage = "StateProvince cannot contain numbers.")]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(3)]
        public string Prop1{ get; set; }

        [Required]
        [StringLength(10)]
        [RegularExpression(@"^(\d{5}(?:\-\d{4})?)$", ErrorMessage = "ZipCode not valid.")]
        public string Prop1 { get; set; }

        [StringLength(30)]
        [RegularExpression(@"(1 )?\d{3}-\d{3}-\d{4}", ErrorMessage = "Telephone not valid.")]
        public string Prop1{ get; set; }      

        public DateTime Prop1{ get; set; }

        public bool DeliveryComplete { get; set; }

        [StringLength(10)]
        public string Prop1{ get; set; }

        [StringLength(50)]
        public string Prop1{ get; set; }

        public DateTime? Prop1{ get; set; }

        [StringLength(50)]
        public string Prop1{ get; set; }

        public DateTime? Prop1{ get; set; }

        [StringLength(50)]
        public string Prop1{ get; set; }

       
        [StringLength(50)]
        public string Prop1{ get; set; }

        public DateTime? Prop1{ get; set; }

        public DateTime Prop1{ get; set; }

       
        [StringLength(50)]
        public string Prop1{ get; set; }

        public DateTime Prop1{ get; set; }


        [XmlArrayItemAttribute("Item", IsNullable = false)]
        public IEnumerable<InboundDeliveryLine> InboundDeliveryLines { get; set; } 
    }


public abstract class ValidatableObject
    {
        /// <summary>
        /// Determines whether this object is valid.
        /// </summary>
        /// <param name="validationResults">A collection to hold each failed validation.</param>
        /// <returns>returns true if object is valid or false otherwise.</returns>
        public virtual bool TryValidate(out ICollection<ValidationResult> validationResults)
        {
            validationResults = new List<ValidationResult>();

            Validator.TryValidateObject(this, new ValidationContext(this), validationResults, true);

            return !validationResults.Any();
        }

        /// <summary>
        /// Determines whether this object is valid
        /// </summary>
        /// <exception cref="ValidationException">Instance is not valid</exception>
        public virtual void Validate()
        {
            Validator.ValidateObject(this, new ValidationContext(this), true);
        }
    }

 [HttpPost]
        public async Task<HttpResponseMessage> Save(Entities.Generated.InboundDelivery inboundDeliveryXml)
        {

            if (inboundDeliveryXml == null)
            {
                return Request.CreateResponse(HttpStatusCode.NoContent, Resources.InBoundXmlIsEmpty);
            }

            try
            {
                
                //Convert raw data to Business Domain Object
                Shared.Common.Entities.InboundDelivery inboundDeliveryEntity = CreateInboundDelivery(inboundDeliveryXml);

                    //validate
                    ICollection<ValidationResult> validationResults;
                    bool isInboundDeliveryValid = inboundDeliveryEntity.TryValidate(out validationResults);

                    if (isInboundDeliveryValid)
                    {
                        
                        //Save 
                        switch (inboundDeliveryEntity.DeliveryQualifier.Trim())
                        {
                            case DELIVERYQUALIFIER_ORI:

                                await _receivingRepository.SaveInboundDelivery(inboundDeliveryEntity);

                                break;

                            case DELIVERYQUALIFIER_DEL:

                                bool IsGoodsRecieved = await CheckGoodsReciept(inboundDeliveryEntity);

                                if(!IsGoodsRecieved)

                                await _receivingRepository.SaveInboundDelivery(inboundDeliveryEntity);

                                break;
                            default:

                                Request.CreateResponse(HttpStatusCode.BadRequest, Resources.InvalidDeliveryQualifier);

                                break;
                        }

                        return Request.CreateResponse(HttpStatusCode.OK);
                    }
                    else // Validation On Object Failed
                    {
                        StringBuilder validationMsgs = GetValidationMessages(validationResults);
                        return Request.CreateResponse(HttpStatusCode.BadRequest, validationMsgs.ToString());
                    }

                
            }
            catch (Exception exception)
            {
                var errorMessage = $"Error from Inbound Delivery web api with exception {exception.InnerException?.Message ?? exception.Message}";
                SetRawInterfaceStatus((int)TransferStatus.Error, errorMessage);
                return Request.CreateErrorResponse(HttpStatusCode.BadRequest, errorMessage);
            }
            finally
            {
                //save raw xml posted
                string inboundXml = GetRawXml();
                initializeRawInterfaceData(inboundXml);
                await _receivingRepository.SaveRawInterfaceData(User.Identity.Name, _rawInterfaceData);
            }

        }

private string GetRawXml()
        {
            string inboundXml;
            using (var stream = new System.IO.MemoryStream())
            {
                var context = (System.Web.HttpContextBase)Request.Properties["MS_HttpContext"];
                context.Request.InputStream.Seek(0, SeekOrigin.Begin);
                context.Request.InputStream.CopyTo(stream);
                inboundXml = Encoding.UTF8.GetString(stream.ToArray());
            }

            return inboundXml;
        }




 public class InboundDeliveryController : ApiController
    {
        private const string DELIVERYQUALIFIER_ORI = "ORI";
        private const string DELIVERYQUALIFIER_DEL = "DEL";
        private const string DELIVERY_DATE_FORMAT = "yyyymmdd";

        private readonly IReceivingRepository _receivingRepository;
        private readonly string _plantCode;
        private RawInterfaceData _rawInterfaceData;
        
        public InboundDeliveryController(IReceivingRepository receivingRepository, string plantCode)
        {
            _receivingRepository = receivingRepository;
            _plantCode = plantCode;
            _rawInterfaceData = new RawInterfaceData();
        }
       
        [HttpPost]
        public async Task<HttpResponseMessage> Save(Entities.Generated.InboundDelivery inboundDeliveryXml)
        {

            if (inboundDeliveryXml == null)
            {
                return Request.CreateResponse(HttpStatusCode.NoContent, Resources.InBoundXmlIsEmpty);
            }

            try
            {
                
                //Convert raw data to Business Domain Object
                Shared.Common.Entities.InboundDelivery inboundDeliveryEntity = CreateInboundDelivery(inboundDeliveryXml);

                    //validate
                    ICollection<ValidationResult> validationResults;
                    bool isInboundDeliveryValid = inboundDeliveryEntity.TryValidate(out validationResults);

                    if (isInboundDeliveryValid)
                    {
                        
                        //Save 
                        switch (inboundDeliveryEntity.DeliveryQualifier.Trim())
                        {
                            case DELIVERYQUALIFIER_ORI:

                                await _receivingRepository.SaveInboundDelivery(inboundDeliveryEntity);

                                break;

                            case DELIVERYQUALIFIER_DEL:

                                bool IsGoodsRecieved = await CheckGoodsReciept(inboundDeliveryEntity);

                                if(!IsGoodsRecieved)

                                await _receivingRepository.SaveInboundDelivery(inboundDeliveryEntity);

                                break;
                            default:

                                Request.CreateResponse(HttpStatusCode.BadRequest, Resources.InvalidDeliveryQualifier);

                                break;
                        }

                        return Request.CreateResponse(HttpStatusCode.OK);
                    }
                    else // Validation On Object Failed
                    {
                        StringBuilder validationMsgs = GetValidationMessages(validationResults);
                        return Request.CreateResponse(HttpStatusCode.BadRequest, validationMsgs.ToString());
                    }

                
            }
            catch (Exception exception)
            {
                var errorMessage = $"Error from Inbound Delivery web api with exception {exception.InnerException?.Message ?? exception.Message}";
                SetRawInterfaceStatus((int)TransferStatus.Error, errorMessage);
                return Request.CreateErrorResponse(HttpStatusCode.BadRequest, errorMessage);
            }
            finally
            {
                //save raw xml posted
                string inboundXml = GetRawXml();
                initializeRawInterfaceData(inboundXml);
                await _receivingRepository.SaveRawInterfaceData(User.Identity.Name, _rawInterfaceData);
            }

        }

        private string GetRawXml()
        {
            string inboundXml;
            using (var stream = new System.IO.MemoryStream())
            {
                var context = (System.Web.HttpContextBase)Request.Properties["MS_HttpContext"];
                context.Request.InputStream.Seek(0, SeekOrigin.Begin);
                context.Request.InputStream.CopyTo(stream);
                inboundXml = Encoding.UTF8.GetString(stream.ToArray());
            }

            return inboundXml;
        }

        private async Task<bool> CheckGoodsReciept(Shared.Common.Entities.InboundDelivery inboundDeliveryEntity)
        {
            bool isGoodsRecieved = false;
            foreach (var inboundDeliveryLine in inboundDeliveryEntity.InboundDeliveryLines)
            {
                DateTime? goodsReceiptDate = await _receivingRepository.GetGoodsReceiptDate(inboundDeliveryLine);

                if (goodsReceiptDate == null || goodsReceiptDate.HasValue == false)
                {
                    inboundDeliveryEntity.IsDeleted = true;
                    isGoodsRecieved = false;
                }
                else
                {                    
                    SetRawInterfaceStatus((int)TransferStatus.Error, TransferStatus.InProcess.ToString());
                    isGoodsRecieved = true;
                }
            }
            return isGoodsRecieved;
        }

        private static StringBuilder GetValidationMessages(ICollection<ValidationResult> validationResults)
        {
            StringBuilder sb = new StringBuilder("The following validation errors occured on the InBoundDelivery XML:");
            sb.AppendLine("\n");
            foreach (ValidationResult vr in validationResults)
            {
                foreach (string member in vr.MemberNames)
                {
                    sb.Append($" Field Names With errors:");
                    sb.Append($"{member}    ");
                }
                sb.AppendLine("\n");
                sb.Append($"Error Message: {vr.ErrorMessage} ");
                sb.AppendLine("\n");

            }

            return sb;
        }

        private void SetRawInterfaceStatus(int statusId,string message)
        {
            this._rawInterfaceData.StatusId = statusId;
            this._rawInterfaceData.StatusMessage = message;
        }

        private bool IsXml()
        {
            
            if (this.Request == null || this.Request.Content == null || this.Request.Content.Headers == null || this.Request.Content.Headers.ContentType == null)
            {
                return false;
            }
            MediaTypeHeaderValue contentType = this.Request.Content.Headers.ContentType;
            return
                 contentType.MediaType.Equals("text/xml", StringComparison.OrdinalIgnoreCase);
        }

        private void initializeRawInterfaceData(string data)
        {
            this._rawInterfaceData.ServiceId = Resources.InboundDeliveryProcessName;
            this._rawInterfaceData.StatusId = (int)TransferStatus.Ready;
            this._rawInterfaceData.StatusMessage = TransferStatus.Ready.ToString();
            this._rawInterfaceData.Data = string.IsNullOrEmpty(data) ? "" : SecurityElement.Escape(data);          
           
        }

        private Shared.Common.Entities.InboundDelivery CreateInboundDelivery(Entities.Generated.InboundDelivery inboundEntity)
        {
            var inboundDelivery = new Shared.Common.Entities.InboundDelivery
            {
                   DeliveryNumber = inboundEntity.DeliveryNumber,
                   PlantCode = this._plantCode,
                   IsDeleted = false,
                   PartnerQualifier = inboundEntity.PartnerQualifier,
                   DeliveryQualifier = inboundEntity.DeliveryQualifier,                 
                   VendorNumber = inboundEntity.VendorNumber,
                   VendorName = inboundEntity.VendorName,
                   Street1 = inboundEntity.Street1,
                   Street2 = inboundEntity.Street2,
                   City = inboundEntity.City,
                   StateProvince = inboundEntity.StateProvince,
                   Country = inboundEntity.Country,
                   ZipCode = inboundEntity.ZipCode,
                   Telephone = inboundEntity.Telephone,
                   CreatedBy = User.Identity.Name,
                   CreatedDate = DateTime.Now,
                   ModifiedBy = User.Identity.Name,
                   ModifiedDate = DateTime.Now,
                   DeliveryComplete = false
                  
            };
            DateTime deliveryDate;
            if (DateTime.TryParseExact(inboundEntity.DeliveryDate, DELIVERY_DATE_FORMAT, new CultureInfo("en-US"), DateTimeStyles.None, out deliveryDate))
               inboundDelivery.DeliveryDate = deliveryDate;

            if (inboundEntity.InboundDeliveryLines.Length > 0)
            {
                List<InboundDeliveryLine> inboundDeliveryLines = new List<InboundDeliveryLine>();
                foreach (var inboundEntityDeliveryLine in inboundEntity.InboundDeliveryLines)
                {
                    var inboundDeliveryLine = new Shared.Common.Entities.InboundDeliveryLine
                    {
                        DeliveryNumber = inboundEntity.DeliveryNumber,
                        DeliveryLineNumber = inboundEntityDeliveryLine.PurchaseOrderLineNumber,
                        ProductId = inboundEntityDeliveryLine.ProductId,
                        PlantCode = this._plantCode,
                        PurchaseOrderLineNumber = inboundEntityDeliveryLine.PurchaseOrderLineNumber,                       
                        SapStorageLocation = inboundEntityDeliveryLine.SapStorageLocation,
                        PrimaryQuantity = inboundEntityDeliveryLine.PrimaryQuantity,
                        PrimaryUOM = inboundEntityDeliveryLine.PrimaryUOM,
                        AlternateQuantity = inboundEntityDeliveryLine.AlternateQuantity,
                        AlternateUOM = inboundEntityDeliveryLine.AlternateUOM,
                        CreatedBy = User.Identity.Name,
                        CreatedDate = DateTime.Now,
                        ModifiedBy = User.Identity.Name,
                        ModifiedDate = DateTime.Now
                    };

                    inboundDeliveryLines.Add(inboundDeliveryLine);
                }
                inboundDelivery.InboundDeliveryLines = inboundDeliveryLines;
            }

           return (inboundDelivery);

        }


    }







