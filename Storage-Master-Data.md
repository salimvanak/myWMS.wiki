Storage master data is usually setup before the WMS is put into production.  It describes the logical topology of the warehouse.  

## Zones
Zones model areas of the warehouse that have some special property.  For example, a cold store would be a zone.  Stock items can then be set so that they are only stored in that zone.

## Location clusters
A location cluster is a group of locations that have the same spacial characteristics.

## Functional Areas
Functional areas divide the warehouse into logical area.  For example, functional area might include a Picking Area, a Goods In area and a Goods Out ares.

## Working Area Positions

## Rack
A rack denotes a physical storage rack with the warehouse.  Multiple storage locations are assigned to a rack and multiple racks will be assigned to an aisle.  In this ways storage locations are organised into racks and aisles.

## Unit load types
A unit load type defines a physical stock container that is used in the warehouse.  This might be a pallet, or a storage container.  Each unit load type has a physical size as well as a weight capacity.  The unit load type many also have a weight associated with it. 

## Unit load
A unit load is a single container capable of hold stock.  Each unit load will be a single unit load type.
Unit loads are stored in locations and have a weight that is the weight of the unit load type plus the weight of stock contained on the unit load.  A unit load is stored in a single Storage location. 

## Storage location types
A storage location type defines the size and carrying capacity if a location with in the warehouse.  Each storage location will be one of a number of storage location types with the warehouse.   

## Storage location
A storage location is a physical location where stock is stored.  Each storage location is of a single location type, and can have a location within the warehouse set by an (X,Y,Z) cartesian co-ordinate.
Storage location require a label or name, this is discussed in the section Storage Location Labels.

## Capacities (or capacity constraints)
A capacity is a constraint that dictates what unit load types can be stored in which storage location type.
Also a capacity constraint defined how many unit load types will fit into a storage location type.
A storage location type might be able to store multiple types of unit load.  For example, a location capable of storing a palette might also be used to store 4 smaller containers.

## Fixed location assignments
A fixed location is a storage location that will contain a single item of stock for order picking. As the name suggests, a fixed location is reserved for the assigned stock item and cannot store any other stock item. Typically this location will contain an open pallet of loose items.  Replenishment procedures will then top up the fixed location as the stock is depleted.


