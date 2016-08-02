xsd ProcessOrder.xsd /c /nologo /f /n:Protein.ShopFloor.Shared.Common.Entities


using Protein.ShopFloor.Shared.Common.Entities;
using Protein.ShopFloor.Dashboard.Controllers;
using Protein.ShopFloor.Dashboard.Models;
using Protein.ShopFloor.Shared.Common.Repositories;
using System.Collections.Generic;
using System.Web.Mvc;
using Moq;
using Xunit;

namespace Protein.ShopFloor.Dashboard.UnitTests
{
   
    public class VendorEstablishmentsUnitTests
    {
       
        [Fact]
        public void GetVendorEstablishmentsTest()
        {
            var vendor = new VendorEstablishment
            {
                EstNumber = "987654323",
                Name = "Vendor 1",
                Location = "Burbank"
               
            };
            List<VendorEstablishment> vendors = new List<VendorEstablishment>();
                vendors.Add(vendor);
            var mock = new Mock<IReceivingRepository>();
            mock.Setup(x => x.GetVendorEstablishments()).ReturnsAsync(vendors);

            var task = mock.Object.GetVendorEstablishments();

            Assert.True(task.IsCompleted);
            Assert.Equal(vendors, task.Result);

        }
        
        [Fact]
        public void GetVendorEstablishmentTest()
        {
            var mock = new Mock<IReceivingRepository>();
            var vendor = new VendorEstablishment
            {
                EstNumber = "987654323",
                Name = "Vendor 1",
                Location = "Burbank"
                
            };
            mock.Setup(f => f.GetVendorEstablishment(vendor.EstNumber)).ReturnsAsync(vendor);

            var task = mock.Object.GetVendorEstablishment(vendor.EstNumber);

            Assert.True(task.IsCompleted);
            Assert.Equal(vendor, task.Result);
        }

        [Fact]
        public void DeleteVendorEstablishmentTest()
        {
            var mock = new Mock<IReceivingRepository>();
            var vendor = new VendorEstablishment
            {
                EstNumber = "987654323",
                Name = "Vendor 1",
                Location = "Burbank"
            };
          
            mock.Setup(f => f.DeleteVendorEstablishment(vendor.EstNumber));

            var task = mock.Object.DeleteVendorEstablishment(vendor.EstNumber);

            Assert.True(task.IsCompleted);
            
        }

        [Fact]
        public void SaveVendorEstablishmentTest()
        {
            var mock = new Mock<IReceivingRepository>();
            var vendor = new VendorEstablishment
            {
                EstNumber = "987654323",
                Name = "Vendor 1",
                Location = "River Side"
            };

            mock.Setup(f => f.SaveVendorEstablishment("pchandana",vendor));

            var task = mock.Object.SaveVendorEstablishment("pchandana", vendor);

            Assert.True(task.IsCompleted);

        }

        //controller tests
        [Fact]
        public void VendorEstablishmentsRendersViewData()
        {
            //arrage Mocks
            var lookupRepoService = new Mock<ILookupRepository>();
            var recievingRepoService = new Mock<IReceivingRepository>();
            recievingRepoService
                .Setup(v => v.GetVendorEstablishments())
                .ReturnsAsync(new List<VendorEstablishment>
                {
                    new VendorEstablishment {  EstNumber = "987654323", Name = "Vendor 1", Location = "Location 1"},
                    new VendorEstablishment {  EstNumber = "987654324", Name = "Vendor 2", Location = "Location 2"}
                });

            // Target object
            var controller = new VendorController(lookupRepoService.Object,recievingRepoService.Object);
            JsonResult result = controller.List().Result;
            Assert.NotNull(result);
            Assert.IsType<JsonResult>(result);           
        }
        [Fact]
        public void VendorEstablishmentRendersViewData()
        {
            //arrage Mocks
            var recievingRepoService = new Mock<IReceivingRepository>();
            var lookupRepoService = new Mock<ILookupRepository>();
            var vendor = new VendorEstablishment
            {
                EstNumber = "987654323",
                Name = "Vendor 1",
                Location = "Location 1"
            };
            recievingRepoService.Setup(f => f.GetVendorEstablishment(vendor.EstNumber)).ReturnsAsync(vendor);
            // Target object
            var controller = new VendorController(lookupRepoService.Object,recievingRepoService.Object);
            ViewResult result = (ViewResult)controller.Edit(vendor.EstNumber).Result;
            var viewData = ((EntityModel<VendorEstablishment>)(((ViewResult)result).ViewData.Model)).Entity;

            Assert.NotNull(viewData);
            Assert.Equal("987654323", viewData.EstNumber);          
            Assert.Equal("Vendor 1", viewData.Name);
        }
    }
}




using Protein.ShopFloor.Shared.Common.Entities;
using Protein.ShopFloor.Dashboard.Controllers;
using Protein.ShopFloor.Shared.Common.Repositories;
using System.Collections.Generic;
using System.Web.Mvc;
using Moq;
using Xunit;

namespace Protein.ShopFloor.Dashboard.UnitTests
{
   
    public class ProductVendorGTINSUnitTests
    {
       
        [Fact]
        public void GetProductVendorGTINSTest()
        {
            string plantCode = "079";
            string productId = "7010123";
            var vendorgtin = new ProductVendorGTIN
            {
                 PlantCode = "079",
                 ProductId = "7010123",
                 GTIN = "900505000874",
                 Description = "Boneless Ribe ye Li pork"
            };
            List<ProductVendorGTIN> vendorgtins = new List<ProductVendorGTIN>();
            vendorgtins.Add(vendorgtin);
            var mock = new Mock<IProductRepository>();
            mock.Setup(x => x.GetProductVendorGTINS(plantCode, productId)).ReturnsAsync(vendorgtins);

            var task = mock.Object.GetProductVendorGTINS(plantCode, productId);

            Assert.True(task.IsCompleted);
            Assert.Equal(vendorgtins, task.Result);

        }
        
       
        [Fact]
        public void DeleteProductVendorGTINTest()
        {
            var mock = new Mock<IProductRepository>();
            var vendorgtin = new ProductVendorGTIN
           {
                PlantCode = "079",
                ProductId = "7010123",
                GTIN = "900505000874",
                Description = "Boneless Ribe ye Li pork"
            };

            mock.Setup(f => f.DeleteProductVendorGTIN(vendorgtin));

            var task = mock.Object.DeleteProductVendorGTIN(vendorgtin);

            Assert.True(task.IsCompleted);
            
        }

        [Fact]
        public void SaveProductVendorGTINTest()
        {
            var mock = new Mock<IProductRepository>();
            var vendorgtin = new ProductVendorGTIN
            {
                PlantCode = "079",
                ProductId = "7010123",
                GTIN = "900505000874",
                Description = "Boneless Ribe ye Li pork"
            };

            mock.Setup(f => f.SaveProductVendorGTIN("pchandana", vendorgtin));

            var task = mock.Object.SaveProductVendorGTIN("pchandana", vendorgtin);

            Assert.True(task.IsCompleted);

        }

        //controller tests
        [Fact]
        public void ProductVendorGTINsRendersViewData()
        {
            //arrage Mocks
            string plantCode = "079";
            string productId = "7010123";

            var productRepoService = new Mock<IProductRepository>();           
            productRepoService
                .Setup(v => v.GetProductVendorGTINS(plantCode, productId))
                .ReturnsAsync(new List<ProductVendorGTIN>
                {
                    new ProductVendorGTIN {  PlantCode = "079", ProductId = "7010123", GTIN = "900505000874", Description = "Boneless Ribe ye Li pork"},
                    new ProductVendorGTIN {  PlantCode = "079", ProductId = "7010123", GTIN = "900505000872", Description = "Chicken leg quarters"}
                });

            // Target object
            var controller = new ProductController(productRepoService.Object, plantCode);
            JsonResult result = controller.List().Result;
            Assert.NotNull(result);
            Assert.IsType<JsonResult>(result);           
        }
        
    }
}



