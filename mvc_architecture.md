### Structure
- The Model-View-Controller architectural pattern separates an application into three main groups: Model, Views and Controllers.
- Data model contains the definition
- Guid -> globally unique identifier. When accessed simultaneously it will not provide duplicates.

### Flow 
- User *requests* to the *Controller*. Controller *contacts* the *Model* which contacts the *database* for data(Abstraction layer).
- The *Model* *returns* the data back to Controller which delivers it to *View*.
- The *View* shows the user the result.

## Model 
- Modal manages application data, business logic and interactions with database.
- Since it contains information name it with Info word.
- Model contains the get and set methods
- Core consists of Models and does not depend on anything.

## Storage/ Persistance
- Create a file called `Repository` to store the values. The input in the model.
- A list can be created as a private list.
- It involves create, read, update, delete.
- It should only store values and not verifying.
- Cloning should be done here.
- CRUD operations are done.

## Services
- It checks for edge cases.
- Acts as a bridge between repository and UI.

### UI/ View
- Handles the presentation layer and displays data to users through user interface.

## Helper class
- Contains common checks that can be grown like verifying name and emails
- Helper methods should always be static.

### Notes
- Field values should not be exposed 
- In general, properties should be public
- Class name and Property name should not be same
- If there is only get accessor set will be zero
- `required` requires to set the values
- `Dependency Injection (DI)` is a design pattern where a class’s required dependencies are provided from an external source rather than being created internally.