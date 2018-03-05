In MyWMS a client can own any user, material, storage locations, stocks and orders.  Clients are only permitted to work within their own data, the data of other client is not visible.

## The System Client
The system client is the default client in the system.  The system client also serves as the owner of non client related data that is available to all clients.  The system client owns everything and can alter data owned by other clients in the system.

## Configuration
The client control is used in one of the following ways:
1. Only the system client.  The remove the functionality if a client and also remove the overhead of different clients in the system.

1. More than one client and all users are assigned to the System Client.  In this configuration all users can handle all processes of the system.  However it is possible to assign both stock and locations to a specific client there by dividing the warehouse into different clients.  Stock belonging to a client will only be stored in that clients locations.

1. More than one client and users are assigned to a specific client.  It is still possible to differentiate both locations and stock with the warehouse by client.  In this case a user can only see and manipulate data for their own client.  The cannot see or alter data belonging to another client, there by allowing groups of users to be isolated from other clients stock, storage and user within the same system.

It is also possible to create a hybrid system with users assigned to both the System Client and Non System Clients.  This would create a groups of users capable of working with all clients and those user that are client specific.