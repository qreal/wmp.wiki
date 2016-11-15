# General rules of first line and infrastructure services separation 

Current implementation of system divides system into two parts. The first one is for db and other infrastructure services and the second one is for the user-session services. Obviously, from the user-session you cannot (and should not) access the whole data. This is why responsibility for data is divided in two parts. First line services (Dashboard, Editor and other services maintaining the client) do not have access to the data out of user session. As for infrastructure services, they have access to the whole data. While implementing new functionality follow the instructions:

1. If functionality influence the objects which are available to the current user and no others, this is functionality is for the first line services. Implement it in the frame of already existing code or create new first line service.

2. If functionality influence the objects which belong to various users, this is functionality for  infrastructure services and affiliated with them. Implement it as the superstructure of the one of already existing codes or create totally new infrastructure service.

You can find ER-diagram of the data scheme in the architecture project (db-services-implementation-scheme). ER-diagram of the logical data scheme is presented there as well in the frame of one session (db-services-user-session-scheme).

# Db-diagram service

This service gives CRUD interface to diagrams and folders. What is more, using CRUD is connected with some special issues.

## Internal and external representation of the data

The internal representation of the data of the diagram service differs from external representation one which is available for the first line services. All the folders storing in db-diagram service have “many to many” relation. But at the rest of the system folders have “one to many” relation. How could it be this way? In fact, every request to db-diagram service starts from converting internal representation into external or vice versa. In the frame of inner representation the pair (user and folder's parent) is unique. In the frame of outer representation it is true as well for the reason that in the context of one session all the folders are in “one to many” relation. When a folder is being transferring to db-diagram service, method of RelationMapping class is being called, which performs converting a folder from external representation to internal.

It can be done the following way:

1. All directly transferred folders are converted to internal representation, fields are filled if it is possible (in particular, childrenFolders and parentFolders presented that have been transferred in the frame of the same request are converted).

2. If a folder was saved, the last saved copy would be loaded, and the parents of this copy would be added to parentFolders if they were not directly transferred in the request.

3. If a folder was not saved and a folderParentId is set up, a parent with named id would be loaded, and it would be added to the parentFolders, if a folder was not transferred in the request.  
Please pay your attention that we are not considering the situations when a child folder exists in internal representation, but has not been presented in external one. If it could be so, it would mean that a folder with a major group of owners belongs to a folder with minor group of owners. But it does not seem sensible in this area of business.

Converting internal representation to external one is a little bit easier for the reason that we do not add new information, but erase excess. However, it has its own special features. While converting internal representation we need to know the id of the session (user name), because only in this case we are able to build “one to many” folder tree right.

It can be done the following way:

1. All the fields except of parents and children are converted directly.

2. Among the parents a folder with the owner equal to session id is looked for. It’s id is added to folderParentId.

3. Children are converted to external representation using the same algorithm and added to childrenFolders field of external representation. The rest of converting process are done using recursive algorithms.
