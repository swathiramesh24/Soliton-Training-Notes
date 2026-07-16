### Naming Conventions
- Dont use underscores
- Pascal case : Anything that is a class, method or property that is exposed outside
- Camel case : 
- private values should be started with `underscore`. Ex: _sample
- interface should start with `i` prefix

### Structure
- Data model contains the definition
- Guid -> globally unique identifier. When accessed simultaneously it will not provide duplicates

- Start with Model, Controller, Viewer'

## Model 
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

## Helper class
- Contains common checks that can be grown like verifying name and emails

### Notes
- Field values should not be exposed 
- In general, properties should be public
- Class name and Property name should not be same
- If there is only get accessor set will be zero
- `required` requires to set the values
- `Dependency Injection (DI)` is a design pattern where a class’s required dependencies are provided from an external source rather than being created internally.
