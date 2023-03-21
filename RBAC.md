Authentication and Role Based Access Control in Gordian Knot.

The RBAC feature was built from scratch it uses the following collections in Mongo:

Roles
Users
Projects
Permissions
Resources 

* On the next refactor the collections for Permissions and Resources are going to be removed. They will be embedded in the Role. 

Roles
-_id: ObjectId
-name: String
--permissions: Array<Permission>
--resources: Array<Resource>
--project: ObjectId(project)

Users
-roles: Array<Role>
-projects: Array<Project>

Projects:
-users: Array<User>
-roles: Array<Role>

---

Authentication Middleware 

When the user successfully log into the system, its MongoDb _id will be attached to the Json Web Token. 
When it access a protected route the Authentication middleware will check the validity of the token. 

Once it´s valid the middleware will call the DB, populate the user roles and save the current project of the user. 

---

Authorization
 