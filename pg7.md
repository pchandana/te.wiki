declare @IncludeApproved bit = 1;
declare @IncludeDeleted bit = 0;
;WITH Lines_CTE (DeliveryNumber, TotalPrimaryQuantity)  
AS  
(  
   SELECT  lines.DeliveryNumber as DeliveryNumber, SUM(PrimaryQuantity) as TotalPrimaryQuantity
   FROM   caseready.InboundDeliveryLines lines where lines.PlantCode = '3805'
   Group by lines.DeliveryNumber,lines.PlantCode 
),
Cases_CTE (DeliveryNumber, RecieveQty,[Weight],RecieveDate)  
AS  
(  
   SELECT  cases.InboundDeliveryNumber as DeliveryNumber, COUNT(*) as RecieveQty , SUM(cases.[Weight]) as [Weight],MIN(cases.InventoryEntryDate)
   FROM    caseready.InventoryCases cases  
   Where   cases.EntryInventoryMovementTypeId = 101  and cases.PlantCode = '3805'
   Group by cases.InboundDeliveryNumber,cases.PlantCode
)
,
deliveries_cte([Status],DeliveryDate,DeliveryNumber,PurchaseOrderNumber,Vendor,OrderQuantity,RecieveQty,OrderWeight,RecieveDate,RecieveWeight,ApprovedDate,IsDeleted)
AS
(
SELECT  
'' as Status,
headers.DeliveryDate as DeliveryDate,
headers.DeliveryNumber as DeliveryNumber,
isnull(headers.PurchaseOrderNumber,'') as PurchaseOrderNumber,
headers.VendorName as Vendor,
Lines_CTE.TotalPrimaryQuantity as OrderQuantity,
'' as OrderWeight,
Casess_CTE.RecieveQty as RecieveQty,
cast(Casess_CTE.RecieveDate as date) as RecieveDate,
Casess_CTE.[Weight] as RecieveWeight,
ApprovedDate,
IsDeleted    

FROM           
 caseready.InboundDeliveries headers INNER JOIN
 Lines_CTE Lines_CTE ON headers.DeliveryNumber = Lines_CTE.DeliveryNumber
 left JOIN
 Cases_CTE Casess_CTE ON headers.DeliveryNumber = Casess_CTE.DeliveryNumber

 WHERE 
headers.DeliveryDate >= cast(CONVERT(VARCHAR(24),'20160819',120) as date) 
 AND headers.DeliveryDate <= cast(CONVERT(VARCHAR(24),'20160823',120) as date)
 AND headers.DeliveryComplete = 0 
 --AND headers.ApprovedDate is null
 --AND headers.IsDeleted = 0
)


select 
[Status],DeliveryDate,DeliveryNumber,PurchaseOrderNumber,Vendor,OrderQuantity,RecieveQty,OrderWeight,RecieveDate,RecieveWeight
from deliveries_cte deliveries
Where 1 = (case when (case when deliveries.ApprovedDate is null then @IncludeApproved end) = 0 
 then 1 when (case when deliveries.ApprovedDate is null or deliveries.ApprovedDate is not null then @IncludeApproved end) = 1 then 1 else 0 end)
 AND 1 = (case when (case when deliveries.IsDeleted = 0 then @IncludeDeleted end) = 0 
 then 1 when (case when deliveries.IsDeleted in (1,0) then @IncludeDeleted end) = 1 then 1 else 0 end)
 ;
 