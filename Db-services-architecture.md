# General rules of first line and infrastructure services separation 

Current implementation of system divides system into two parts. The first one is for db and other infrastructure services and the second one is for the user-session services. Obviously, from the user-session you cannot (and should not) access the whole data. This is why responsibility for data is divided in two parts. First line services (Dashboard, Editor and other services maintaining the client) do not have access to the data out of user session. As for infrastructure services, they have access to the whole data. While implementing new functionality follow the instructions:

1. If functionality influence the objects which are available to the current user and no others, this is functionality is for the first line services. Implement it in the frame of already existing code or create new first line service.

2. If functionality influence the objects which belong to various users, this is functionality for  infrastructure services and affiliated with them. Implement it as the superstructure of the one of already existing codes or create totally new infrastructure service.

You can find ER-diagram of the data scheme in the [architecture project](https://github.com/qreal/wmp/tree/master/UML) (db-services-implementation-scheme diagram). ER-diagram of the logical data scheme is presented there as well in the frame of one session (db-services-user-session-scheme diagram).

