  private renderBreadcrumb(table: DataTables.DataTable): void {
            var selectedRow = table.row('.selected').data() as any;
            if (selectedRow)
               {
                var links = '<a href="#" class="delete-app"><span class="glyphicon glyphicon-remove"></span> uninstall</a>';

                if (row.UpdateStatus === 6) {
                    links = links
                        + ' | '
                        + '<a href="#" class="confirm-install"><span class="glyphicon glyphicon-check"></span> confirm install</a>'
                }
                return links;
            }

            //
            var breadcrumb = $('#breadcrumb-list');
            var path = new Array();
            var breadcrumbLable;
            var breadcrumbElements = breadcrumb.children('li');
            for (var i = 0; i < breadcrumbElements.length; i++) {
                var undecoratedLabel = breadcrumbElements[i].firstChild.nodeValue;
                if (undecoratedLabel === undefined) {
                    breadcrumbLable = breadcrumbElements[i].firstChild.firstChild.nodeValue;
                }
                path.push(breadcrumbLable);
            }

            //
        }

        private extractLabel(element: any): string {
            var undecoratedLabel = element.firstChild.data
            if (undecoratedLabel === undefined) {
                return element.firstChild.firstChild.data;
            }
            return undecoratedLabel;
        }

        private extractPath(elements: any): Array<string> {
            var path = new Array()
            for (var i = 0; i < elements.length; i++) {
                path.push(this.extractLabel(elements[i]));
            }
            return path;
        }

        private setupBreadcrumb(table: DataTables.DataTable): void {

            $("#approve").on("click", (e: JQueryEventObject) => {
                e.preventDefault();

                var selectedRow = table.row('.selected').data() as any;

                if (selectedRow) {
                    var deliveryNumber = selectedRow ? selectedRow.DeliveryNumber : "";
                    $("#approve-delivery-modal").modal("show");
                }
                else {
                    Toastr.warn("Please select a Delivery.");
                }
            });

            var breadcrumb = $('#breadcrumb-list').breadcrumb(options);
            breadcrumb.push('Level');

            $('#breadcrumb-list').on('change', function (el, path) {
                // do something ...
            })

            $("#approve-delivery-form").submit((e: JQueryEventObject) => {
                e.preventDefault();
                var selectedRow = table.row('.selected').data() as any;
                var deliveryNumber = selectedRow ? selectedRow.DeliveryNumber : "";
                var form = $(e.target);
                if (form.valid() === true) {

                    $.post(approveDeliveryUrl,
                        { deliveryNumber: deliveryNumber })
                        .done(function () {
                            $("#approve-delivery-modal").modal('hide');
                            Toastr.success("Delivery Approved.");
                        })
                        .fail(function () {
                            Toastr.error("Delivery approval failed.");
                        })
                    //.always(function () {
                    //    table.ajax.reload();
                    //});

                }
            });


        }


private renderDeliveryLineItemsParams(data, t, row, detailUrl): string {
            return "${detailUrl}&deliveryNumber=${row.DeliveryNumber}";
        }

        private renderDeliveryBatchItemsParams(data, t, row, detailUrl): string {
            return "${detailUrl}&deliveryNumber=${row.DeliveryNumber}&deliveryLineItemNumber=${row.LineItemNumber}";
        }

        private renderDeliveryCaseItemsParams(data, t, row, detailUrl): string {
            return "${detailUrl}&deliveryNumber=${row.DeliveryNumber}&deliveryLineItemNumber=${row.LineItemNumber}&deliveryBatchNumber=${row.BatchItemNumber}";
        }



 private setupBreadcrumb(table: DataTables.DataTable, deliveriesListAjaxUrl:string): void {
            var selectedRow = table.row('.selected').data() as any;
            if (selectedRow) {
                var deliveryNumber = selectedRow ? selectedRow.DeliveryNumber : "";
                var deliveryLineItemNumber = selectedRow ? selectedRow.LineItemNumber : "";
                var deliveryBatchNumber = selectedRow ? selectedRow.BatchNumber : "";
                if (deliveryNumber) {
                   
                  //  $('a[href=#Deliveries]').text('Hejsa');
                  //  $("#lnkDeliveries").attr("href", "http://www.w3schools.com/jquery");
                    $('#liDeliveries').show();
                   
                }

                if (deliveryLineItemNumber) {
                    $('#liDeliveryNumber').show();
                    $('a[href=#DeliveryNumber]').text(deliveryNumber);
                }

                if (deliveryBatchNumber) {
                   
                    $('#liDeliveryLineNumber').show();
                    $('a[href=#DeliveryLineNumber]').text(deliveryLineItemNumber);
                }
            }

            $('a[href="#Deliveries"]').click(function () {
                table.ajax.reload(null, false); 
            });

        }



        private JsonResult sampleDeliveries()
        {
            
                var delivery1 = new
                {
                    Status = "Ready",
                    DeliveryDate = DateTime.Now,
                    DeliveryNumber = "12345678",
                    PurchaseOrderNumber = "",
                    Vendor = "Some Vendor",
                    OrderQuantity = "200",
                    OrderWeight = "100",
                    RecieveQty = "150",
                    RecieveDate = DateTime.Now,
                    RecieveWeight = "200"
                };
            
                return Json(new { data = new[] { delivery1 } }, JsonRequestBehavior.AllowGet);


        }
        private JsonResult sampleDeliveryLineItems()
        {
            var deliveryLineItems = new
            {
                LineItemNumber = "020",
                ProductId = "1234567890",
                Description = "Some Description",
                OrderQuantity = "200",
                OrderWeight = "20",
                RecieveQty = "18",
                RecieveWeight = "20"
            };
            var deliveryLineItems1 = new
            {
                LineItemNumber = "021",
                ProductId = "1234567890",
                Description = "Some Description",
                OrderQuantity = "200",
                OrderWeight = "20",
                RecieveQty = "18",
                RecieveWeight = "20"
            };
            return Json(new { data = new[] { deliveryLineItems, deliveryLineItems1 } }, JsonRequestBehavior.AllowGet);
        }
        private JsonResult sampleDeliveryBatchItems()
        {
            var deliveryBatchItems = new
            {
                BatchItemNumber = "12345",
                VendorLot = "Lot # 1234",
                Establishment = "23Y",
                ProductionDate = DateTime.Now.ToShortDateString(),
                UseBy = DateTime.Now.ToShortDateString(),
                ReceivingAge = "20",
                Quantity = "20",
                Weight = "10"
            };
            var deliveryBatchItems1 = new
            {
                BatchItemNumber = "12345",
                VendorLot = "Lot # 1234",
                Establishment = "23Y",
                ProductionDate = DateTime.Now.ToShortDateString(),
                UseBy = DateTime.Now.ToShortDateString(),
                ReceivingAge = "20",
                Quantity = "20",
                Weight = "10"
            };

            return Json(new { data = new[] { deliveryBatchItems, deliveryBatchItems1 } }, JsonRequestBehavior.AllowGet);
        }
        private JsonResult sampleDeliveryCaseItems()
        {
            var deliveryCaseItems = new
            {
                ReceivingTime = DateTime.Now.ToShortTimeString(),
                Shift = 2,
                Status = "In Process",
                Pallet = "pallet number",
                Barcode = "barcode number",
                Weight = "200",
                User = "pchandana"

            };

            var deliveryCaseItems1 = new
            {
                ReceivingTime = DateTime.Now.ToShortDateString(),
                Shift = 2,
                Status = "In Process",
                Pallet = "pallet number",
                Barcode = "barcode number",
                Weight = "200",
                User = "pchandana"

            };

            return Json(new { data = new[] { deliveryCaseItems, deliveryCaseItems1 } }, JsonRequestBehavior.AllowGet);
        }
