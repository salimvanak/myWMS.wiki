## Item units
Every item is assigned a unit of measure.  This is an abstract unit and simply a place holder for different measurements of stock units.  Most warehouses would have one stock units labeled _pieces_

## Item data
Ever stock item or material stored in the warehouse has an entry here.  Item data contains an number (SKU), name of the product and a longer description.  The item data stores any product specific information like a storage zone and weather the item is serialised or has mandatory lot numbers.

## EAN Codes
This area stores stock number (SKU) cross references as well as EAN or UPC barcodes.  Indeed any alternative SKU or barcode can be stored here and link to the Item Data.

## Bill of Materials
Bill of Materials are picking assemblies containing a master item and a number of child items.  When a picking order contains the master item, the pick will actually be for the child items.