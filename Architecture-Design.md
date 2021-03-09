### Architecture Diagram

<img src="https://user-images.githubusercontent.com/24468110/107265457-3fe07e80-6a7f-11eb-9b1f-101df0946b98.png" width="850" height="340">

***

The architecture can be categorized into three layers:

- HTTP/Express Context, that deals with the HTTP side of things 
- Services, that is the core logic of the server
- Data Accessors, which provides abstraction for data access/modification

### Routers (`src/routes`)

Routers will be the first point-of-contact for incoming requests. The routers will pass on the request according to the API endpoint, which will end up calling the corresponding handler. 

*Stack used*: Express (specifically, Express routers)

### Handlers (`src/handlers`, alias: `@handlers`)

Handlers take on the request, and grab all necessary data for the task at hand, be it from URL parameters, request body, query parameters, and so on. It also does basic validation, such as parameter existence and type checks. Afterwards, the handlers will call the relevant services to carry out part of the task. Handlers may call multiple services to do the work.

*Stack used*: Express

### Services (`src/services`, alias: `@services`)

Services are the core of the processing. Essentially, services would call data accessor modules to operate on data.

### Database Models (`src/db`, alias: `@db`)

Database models take care of doing operations on the database.

*Stack used*: Sequelize

### Firebase Models (`src/firebase`, alias: `@fb`)

This is the module that interfaces the operations to the Firebase user storage. Not only CRUD operations on users, the module also authenticates and authorizes users.
