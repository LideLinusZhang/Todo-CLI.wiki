## Command-line Argument Parsing
We use the dynamic dispatching function offered by Clikt to deal with this issue. The user's arguments will be dispatched to the corresponding command class based on the command the user executes. The `run` method in each command class will parse the options and arguments and execute them to fulfill the user's order.

## Database
We use the object-relation mapping function offered by Exposed for database functions. With ORM, tables are created through Kotlin object declaration and rows are mapped to class instances as well. Modifications of the database are also done by calling methods. The `SchemaManager` is used to create tables for fresh installations. No SQL query is used.

## Server Interaction
The CLI simply uses the RESTful API provided by the server. Data are exchanged through JSON strings serialized from shared interfaces provided in a shared library.

For authentication, we use HTTP digest authentication specified by [RFC 2831](https://datatracker.ietf.org/doc/html/rfc2831). Only the salted digest of the user's password is passed along with the username in the HTTP header in RESTful API calls.

## GUI Interaction
Data are returned to the GUI as JSON strings serialized from shared interfaces provided in a shared library.

## Native Executable
We use GraalVM to generate native executables for Windows and Linux. Reflection meta info is added to the CLI project so a native executable can be built and executed without error.