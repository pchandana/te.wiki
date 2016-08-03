
    public class SomeClass: BaseAuditableEntity
    {
        [Display(Name = "VendorEstablishment_EstNumber", ResourceType = typeof(Resources))]
        [Required, StringLength(50)]
        [RegularExpression(@"^[a-zA-Z0-9]*$", ErrorMessage = "Est # should be alphanumeric.")]
        public string EstNumber { get; set; }

        [Display(Name = "VendorEstablishment_Name", ResourceType = typeof(Resources))]
        [Required, StringLength(200)]
        public string Name { get; set; }

        [Display(Name = "VendorEstablishment_Location", ResourceType = typeof(Resources))]
        [Required, StringLength(100)]
        public string Location { get; set; }

        //[Display(Name = "VendorEstablishment__PlantCode", ResourceType = typeof(Resources))]
        //[Required, StringLength(20)]
        //public string PlantCode { get; set; }

    }



  public class Program
    {
        private static readonly ILogFactory _logFactory = new NLogLoggerFactory();
        private static readonly string mutexAppId = $"Global\\{System.Reflection.Assembly.GetExecutingAssembly().GetName().Name}";


        private static RunMode GetRunMode(string[] args)
        {
            if (args == null || args.Length < 1)
            {
                _logFactory.GetLogger().Warn("No argument..Run all services");
                return RunMode.All;
            }

            var listOfServices = (Enum.GetNames(typeof(RunMode))).ToList();

            var itemList = listOfServices.Aggregate((item, nextItem) => string.Concat(item, " ,", nextItem));

            _logFactory.GetLogger().Info($"Available services: {itemList} ");

            if (listOfServices.Contains(args[0]))
            {
                _logFactory.GetLogger().Debug($"Service {args[0]} found in list of available services");
                return (RunMode)Enum.Parse(typeof(RunMode), args[0]);
            }
            _logFactory.GetLogger().Warn($"cannot find any service name: {args[0]}");
            return RunMode.All;
        }

        private static void Main(string[] args)
        {
            using (var mutex = new Mutex(false, mutexAppId))
            {
                if (!mutex.WaitOne(0, false))
                {
                    _logFactory.GetLogger().Error("Intervene start of secondary instance of ScheduledTask1.");
                    // Exit the application.
                    return;
                }

                try
                {
                    // **********************
                    // Insert process code here.
                    // **********************
                    try
                    {
                        _logFactory.GetLogger().Debug("Start integration services");
                        Console.WriteLine(ShowUsage());

                        var runMode = GetRunMode(args);

                        _logFactory.GetLogger().Info($"Run Mode : {runMode}");
                        var dataTransferService = new DataTransferService(_logFactory);
                        dataTransferService.RunServices(runMode).GetAwaiter().GetResult();

                        _logFactory.GetLogger().Debug("End integration services");
                    }
                    catch (Exception exception)
                    {
                        _logFactory.GetLogger().Error($"Error integration services {exception}");
                    }
                }
                catch (Exception exception)
                {
                    _logFactory.GetLogger().Fatal(exception.GetBaseException().Message);
                }

                // **********************
                //        !!STOP!!
                // Do nothing beyond this point.
                // **********************

                // This will release the Mutex and allow a new instance
                // of this process to run.
                mutex.ReleaseMutex();
            }
        }

        private static string ShowUsage()
        {
            return "Usage: Service.exe <ProductService> OR \n" +
                           Service.exe <RackScaleDataService> OR \n" +
                           Service.exe All";
        }
    }


namespace Service
{
    public enum RunMode
    {
        [Description("ProductService")]
        ProductService,

        [Description("RackScaleDataService")]
        RackScaleDataService,

        [Description("All")]
        All
    }

    public class DataTransferService
    {
        private static readonly string _baseUrl = ConfigurationManager.AppSettings["ServerUrl"];
        private readonly ILogFactory _logFactory;
        private readonly IShopFloor2002Repository _sf2002Repository;
        private List<ApplicationSetting> _applicationSettings;

        public DataTransferService(ILogFactory logFactory)
        {
            _logFactory = logFactory;
            var connectionString = ConfigurationManager.ConnectionStrings["ShopFloor2002"].ConnectionString;
            _sf2002Repository = new SF2002Repository(new SqlConnectionFactory(connectionString));
            LoadApplicationSettings().GetAwaiter().GetResult();
        }

        public async Task PerformDataTransfer()
        {
            try
            {
                var plantCode = ConfigurationManager.AppSettings["PlantCode"];

                using (var client = Helper.GetHttpClient())
                {
                    _logFactory.GetLogger().Debug("Getting settings from plant server for Poultry.Interface.ShopFloor2002.");
                    var rowLimit = 0;
                    var rowLimitItem = _applicationSettings.FirstOrDefault(item => item.Code == "RowLimit");
                    if (rowLimitItem != null)
                    {
                        rowLimit = int.Parse(rowLimitItem.Value);
                    }

                    _logFactory.GetLogger().Debug("Getting last Modified Date from plant server for products in plant code {plantCode}");
                    var modifiedDateUri = new Uri(string.Concat(client.BaseAddress.OriginalString, $"product/{plantCode}/lastModifiedDate"));
                    var getResponse = await client.GetAsync(modifiedDateUri);
                    var lastestModifiedDate = (await getResponse.Content.ReadAsAsync<DateTime>());
                    _logFactory.GetLogger().Debug($"Products last Modified date recieved as {lastestModifiedDate} for plant code {plantCode} from plant server ...");

                    _logFactory.GetLogger().Debug($"Retrieving Material Master and Material Details from SF 2002 for plant code {plantCode} ");
                    IEnumerable<Material> sf2002materialdata = (await _sf2002Repository.GetPlantMaterialMasterAndDetailByModifiedDate(plantCode, rowLimit, lastestModifiedDate)).ToList();
                    _logFactory.GetLogger().Debug($"{sf2002materialdata.Count()} Material Master Records retrieved from Shop Floor 2002 for plant code {plantCode} and changed date > {lastestModifiedDate} OR and created date > {lastestModifiedDate}");

                    var productSaveUri = new Uri(string.Concat(client.BaseAddress.OriginalString, $"product/{plantCode}"));
                    _logFactory.GetLogger().Debug($"Sending {sf2002materialdata.Count().ToString()} Material master records to server for mapping to Product and poultry product and saving .... ");
                    _logFactory.GetLogger().Debug("Waiting to recieve from plant server ... ");
                    var result = await client.PostAsJsonAsync(productSaveUri, sf2002materialdata);
                    _logFactory.GetLogger().Debug("Recieved message from plant server ... ");
                    var content = result.Content;
                    var responseMsg = await content.ReadAsStringAsync();
                    var httpStatusCode = (int)result.StatusCode;
                    if (httpStatusCode == 200)
                    {
                        _logFactory.GetLogger()
                            .Debug(
                                $"Http Reponse: {httpStatusCode}.Product and poultry product saved to plant server for {plantCode}. ");
                    }
                    else
                    {
                        _logFactory.GetLogger().Debug($"Http Reponse: {httpStatusCode}.Message recieved from Product Save: {responseMsg}");
                    }
                }
            }
            catch (Exception ex)
            {
                _logFactory.GetLogger().Error("Failed to transfer and save Shop Floor 2002 Data to Plant Floor server API.", ex);
            }
        }

       

        public async Task RunServices(RunMode runServices)
        {
            switch (runServices)
            {
                case RunMode.ProductService:
                    await PerformDataTransfer();
                    break;

                case RunMode.RackScaleDataService:
                    await SaveRackScaleDataAndUpdateTransferStatus();
                    break;

                case RunMode.All:
                    await PerformDataTransfer();
                    await SaveRackScaleDataAndUpdateTransferStatus();
                    break;

                default:
                    throw new ArgumentOutOfRangeException(nameof(runServices), runServices, null);
            }
        }

        public async Task SaveRackScaleDataAndUpdateTransferStatus()
        {
            try
            {
                _logFactory.GetLogger().Debug("Started getting rackscale data");

                using (var client = Helper.GetHttpClient())
                {
                    var response = await client.GetAsync(GetRackScaleDataUri());
                    var result = (await response.Content.ReadAsAsync<IEnumerable<RackScaleData>>()).ToList();
                    _logFactory.GetLogger().Info($"Got {result.Count} rack scale data record");
                    if (result.Any())
                    {
                        // Fill RackScaleData default values
                        FillRackScaleDataDefaultValues(result);

                        foreach (var rackScaleData in result)
                        {
                            try
                            {
                                await _sf2002Repository.MergeRackScaleDataToShopFloor2002(rackScaleData);
                                _logFactory.GetLogger().Debug($"Merged record: {rackScaleData.Barcode}");

                                var postAddress = BuildPostAddress();
                                var updateReponse = await client.PostAsJsonAsync(postAddress, rackScaleData.Barcode);

                                var updateResult = await updateReponse.Content.ReadAsStringAsync();

                                if (!updateReponse.IsSuccessStatusCode)
                                {
                                    _logFactory.GetLogger().Warn($"Not Success...Status Code: {updateReponse.StatusCode}");
                                    _logFactory.GetLogger().Warn(updateResult);
                                }
                                else { _logFactory.GetLogger().Info($"Message from central server: {updateResult}"); }
                            }
                            catch (Exception ex)
                            {
                                _logFactory.GetLogger().Error($"Error while updating transferstatus for record {rackScaleData.Barcode} : {ex}");
                            }
                        }
                    }
                }
                _logFactory.GetLogger().Debug("Finish getting rackscale data with no error");
            }
            catch (Exception exception)
            {
                _logFactory.GetLogger().Error($"Error while saving and updating rackscale data : {exception}");
            }
        }

        private static string BuildInterfaceSettingsUri()
        {
            // get internal settings
            var plantCode = ConfigurationManager.AppSettings["PlantCode"];
            var packageName = ConfigurationManager.AppSettings["PackageName"];

            // Build full address
            var result = new StringBuilder();
            result.Append(_baseUrl);
            result.Append($"workstation/{Environment.MachineName}/{plantCode}/{packageName}/settings");

            return result.ToString();
        }

        private static string BuildPostAddress()
        {
            return ConfigurationManager.AppSettings["RackScaleDataUpdateStatusUri"];
        }

        private static string GetRackScaleDataUri()
        {
            var result = ConfigurationManager.AppSettings["GetRackScaleDataUri"];
            return result;
        }

        private void FillRackScaleDataDefaultValues(IEnumerable<RackScaleData> records)
        {
            foreach (var record in records)
            {
                var priUomItem = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.PriUom");
                record.PriUom = (priUomItem != null) ? priUomItem.Value : "LB";

                var altUomItem = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.AltUom");
                record.AltUom = (altUomItem != null) ? altUomItem.Value : "EA";

                var Type = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.Type");
                record.Type = (Type != null) ? Type.Value : "PROD";

                var subTypeItem = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.SubType");
                record.SubType = (subTypeItem != null) ? subTypeItem.Value : "PRD";

                var openTextItem = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.OpenText");
                record.OpenText = (openTextItem != null) ? openTextItem.Value : "Zero";

                var findWipItem = _applicationSettings.FirstOrDefault(item => item.Code == "RackScaleData.FindWip");
                record.FindWip = (findWipItem != null) && Convert.ToBoolean(findWipItem.Value);
            }
        }

        private async Task LoadApplicationSettings()
        {
            try
            {
                using (var client = Helper.GetHttpClient())
                {
                    // call api to get application settings...
                    _logFactory.GetLogger().Info($"Getting Application Settings");
                    var interfaceSettingsUri = BuildInterfaceSettingsUri();
                    var getSettingsResponse = await client.GetAsync(interfaceSettingsUri);
                    _applicationSettings = new List<ApplicationSetting>();
                    _applicationSettings = (await getSettingsResponse.Content.ReadAsAsync<IEnumerable<ApplicationSetting>>()).ToList();
                    _logFactory.GetLogger().Info($"Got {_applicationSettings.Count} Settings");
                }
            }
            catch (Exception exception)
            {
                _logFactory.GetLogger().Error($"Error while getting application settings {exception}");
            }
        }
    }
}