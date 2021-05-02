# Crudly

Crudly is a CLI tool for generating all of the code necessary for performing CRUD operations in Laravel. All you have to do is start a command-line-based wizard, answer a set of questions and let Crudly do its magic. It generates everything from migrations, model up to the automated tests. 

All of the classes Crudly can generate are:

- Migration for creating the table with all of the properties defined via the wizard
- Model class with configured soft deletion, timestamps and property casts
- Controller for web based CRUD with the following methods fully implemented:
    - `index`   - displays all or paginated model instances
    - `show`    - displays a single model instance 
    - `create`  - displays the page for creating a new model instance
    - `store`   - stores a new model instance
    - `edit`    - displays the page for editing a single model instance
    - `update`  - updates all of the properties of a single model instance
    - `destroy` - deletes (or soft deletes) a single model instance
    - `forceDelete` - completely removes a single model instance
    - `restore` - restores a single soft-deleted model instance
- Form request for web based CRUD with validation rules for all of the properties defined via the wizard
- Feature tests for web based CRUD testing all of the implemented methods
- Controller for API based CRUD
    - `index`   - displays all or paginated model instances using the model resource
    - `show`    - displays a single model instance using the model resource
    - `store`   - stores a new model instance and returns its API resource
    - `update`  - updates all of the properties of a single model instance
    - `destroy` - deletes (or soft deletes) a single model instance
    - `forceDelete` - completely removes a single model instance
    - `restore` - restores a single soft-deleted model instance
- Form request for API based CRUD with validation rules for all of the properties defined via the wizard
- Resource for API based CRUD with all of the properties defined via the wizard mapped
- Feature tests for API based CRUD testing all of the implemented methods
- Placeholder policy for implementing authorization for CRUD actions

You can see an example of all of the generated classes [here](https://github.com/shomisha/crudly/tree/chore/examples/Examples/Post).

To learn how easy it is to use Crudly, and what it does and does not do for you, head on to the [guide for using Crudly](https://github.com/shomisha/crudly/wiki/Using-Crudly).