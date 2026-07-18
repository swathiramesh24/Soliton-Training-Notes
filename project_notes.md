### Naming Conventions
- Dont use underscores
- Pascal case : Anything that is a class, method or property that is exposed outside
- Camel case : 
- private values should be started with `underscore`. Ex: _sample
- interface should start with `i` prefix.
- Use `Pascal case` for primary constructor parameters(type names, properties, methods and constants). 
- Use `Camel case` for primary constructor parameters on class and struct types(method parameters, local variables, private fields).
- Use `required` properties instead of constructors to force initialization of property values.
- `public field names` should start with a capital letter. `private field names` should start with an underscore followed by a lowercase letter.
- Name of the method should always start with a `verb`.
- Name of the property should start with a `capital letter`.
- public methods should be above private methods.

### Language Guidelines
- Use `LINQ` queries and methods for collection manipulation to improve code readability.
- Use `var` only when a reader can infer the type from the expression.
- Use string interpolation to concatenate short strings. Example : string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
- When append strings in loops, especially when you are working with large amount of text, use `System.Text.StringBuilder` object.