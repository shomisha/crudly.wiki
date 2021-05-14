# Configuration

Crudly is completely configurable. What that means is that if you don't like the manner in which something is generated, you are free and able to change it. To understand how to modify the code Crudly generates you need to understand its architecture, and you can do just that by going through this document.

Crudly is composed of `Developer` and `DeveloperManager` classes. `Developer` classes are the ones in charge of actually generating the code, whilst `DeveloperManager` classes are tasked with configuring and instantiating developers.

Developers all have a method called `develop` which is required to return an instance of the `Shomisha\Stubless\Contracts\Code`. [Stubless](https://github.com/shomisha/stubless) is a package for generating PHP source code without using any stubs, and Crudly uses it to to generate all of the classes it generates. If you intend to implement your own developers, be sure to check out the [Stubless docs](https://github.com/shomisha/stubless/wiki) as you will need to use it to implement code generation in your custom developers. All developers have access to an instance of the `DeveloperManager` class that is in charge of them and can use that instance to delegate code generation to other developers.

DeveloperManagers don't have a single point of entry like Developers do, however their main task is reading the configuration, matching which developer is configured for which part of the code generation process and finally instantiating and returning that developer.

## Configurability

As stated before, Crudly is completely configurable. You can completely control the code it generates by choosing which developers will be in charge of developing which part of your CRUD system. Crudly draws its configuration from a config file called [`crudly.php`](https://github.com/shomisha/crudly/blob/master/config/crudly.php), which you can publish using [these instructions](https://github.com/shomisha/crudly/wiki/Using-Crudly#configuration). Whenever you want to change the way some part of the code is generated, you would simply swap out a preconfigured developer with the one you desire.

Basically, all you need to do to swap a developer and end up with different generated code is change the default config file from this:

```php
<?php

use Shomisha\Crudly\Developers\Crud\Api;
use Shomisha\Crudly\Developers\Crud\PolicyDeveloper;
use Shomisha\Crudly\Developers\Crud\Web;
use Shomisha\Crudly\Developers\Factory;
use Shomisha\Crudly\Developers\Migration;
use Shomisha\Crudly\Developers\Model;
use Shomisha\Crudly\Developers\Tests;

return [
    'migrations' => Migration\MigrationDeveloper::class,

    'model' => Model\ModelDeveloper::class,

    'policy' => PolicyDeveloper::class,

    'web.form-request' => Web\FormRequest\WebFormRequestDeveloper::class,

    'web.controller' => Web\CrudControllerDeveloper::class,

    'api.form-request' => Api\FormRequest\ApiFormRequestDeveloper::class,

    'api.resource' => Api\Resource\ApiResourceDeveloper::class,

    'api.controller' => Api\CrudControllerDeveloper::class,

    'factory' => Factory\FactoryClassDeveloper::class,

    'web.tests' => Tests\Web\WebTestsDeveloper::class,

    'api.tests' => Tests\Api\ApiTestsDeveloper::class,
];
```

To this:

```php
<?php

use Shomisha\Crudly\Developers\Crud\Api;
use Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\GetRouteByNameDeveloper;
use Shomisha\Crudly\Developers\Crud\PolicyDeveloper;
use Shomisha\Crudly\Developers\Crud\Web;
use Shomisha\Crudly\Developers\Factory;
use Shomisha\Crudly\Developers\Migration;
use Shomisha\Crudly\Developers\Model;
use Shomisha\Crudly\Developers\Tests;

return [
    'migrations' => Migration\MigrationDeveloper::class,

    'model' => Model\ModelDeveloper::class,

    'policy' => PolicyDeveloper::class,

    'web.form-request' => Web\FormRequest\WebFormRequestDeveloper::class,

    'web.controller' => Web\CrudControllerDeveloper::class,

    'api.form-request' => Api\FormRequest\ApiFormRequestDeveloper::class,

    'api.resource' => Api\Resource\ApiResourceDeveloper::class,

    'api.controller' => Api\CrudControllerDeveloper::class,

    'factory' => Factory\FactoryClassDeveloper::class,

    'web.tests' => Tests\Web\WebTestsDeveloper::class,

    'api.tests' => Tests\Api\ApiTestsDeveloper::class,

    'partials.tests.get-route' => GetRouteByNameDeveloper::class,
];
```

And you would end up from getting tests like this:

```php
public function getUpdateRoute(Teacher $teacher)
{
    throw IncompleteTestException::missingRouteGetter('update');
}

public function user_can_update_teachers()
{
    $user = $this->createAndAuthenticateUser();
    $teacher = Teacher::factory()->create(['email' => 'old@test.com', 'name' => 'Old Name']);
    $data = $this->getTeacherData(['email' => 'new@test.com', 'name' => 'New Name']);
    // You need to manually update the getUpdateRoute() method
    $response = $this->put($this->getUpdateRoute($teacher), $data);
    $response->assertRedirect(route('teachers.index'));
    $response->assertSessionHas('success');
    $teacher->refresh();
    $this->assertEquals('new@test.com', $teacher->email);
    $this->assertEquals('New Name', $teacher->name);
    }
```

To getting tests like this:

```php
public function user_can_update_teachers()
{
    $user = $this->createAndAuthenticateUser();
    $teacher = Teacher::factory()->create(['email' => 'old@test.com', 'name' => 'Old Name']);
    $data = $this->getTeacherData(['email' => 'new@test.com', 'name' => 'New Name']);
    // You get instantly working tests
    $response = $this->put(route('teachers.update', $teacher), $data);
    $response->assertRedirect(route('teachers.index'));
    $response->assertSessionHas('success');
    $teacher->refresh();
    $this->assertEquals('new@test.com', $teacher->email);
    $this->assertEquals('New Name', $teacher->name);
    }
```

This is just a basic example to show you how easy it is to swap developers. Once you get the hang of it, you can make much bigger differences than this one and completely customise the code Crudly generates, if wish to do so.

Please note that the published file contains only the highest level developers. In reality, there are many other configuration values, and all of them are present in the [`defaults.php`](https://github.com/shomisha/crudly/blob/master/config/defaults.php) file which stays in the package folder and should not be published. Basically, you would rarely need to change the configuration present in the config file upon publishing, you are more likely to actually add some of the configuration keys present in `defaults.php` to your `config/crudly.php` file in order to retain all of the default code structure Crudly offers but granularly change only the parts you don't like.

### High level and low level developers

One thing you need to keep in mind is that, architecturally speaking, there are two kinds of developers: high level and low level developers. High level developers are ones that rely upon other developers to do some code generation for them. An example of a high level developer would be a developer that generates a complete class, for an example a controller, and relies on other developers to generate the methods of that controller, one developer per method.

On the other hand, low level developers are standalone developers, ones that do all of their development on their own and don't delegate any of their work to other developers. These developers usually develop a single or a few logically independent lines of code, for instance `$post = Post::find($postId);`.

Why is this important? Well, swapping out low level developers is simple, you just put in a different developer using their config key into `config/crudly.php` and you're good to go. However, thins aren't so simple with high level developers, because you are potentially affecting the utilisation of its subdevelopers. Let's imagine you want to change the aforementioned developer that generates a complete class, if your new developer does not invoke the same subdevelopers the original one does, you cannot expect all of the code the original developer would generate to be generated with the new developer. This might be what you're looking for, however this could also be a potential problem. Either way, it is something to look out for.

## Configuration reference

Below you can find a complete list of all configuration keys, along with a description of what they generate, where they are used, and which developer is used as their default. This is the best place to check which key you need to add to `config/crudly.php` in order to override a certain part of the generated code.

Configuration key|Description|Default developer
---|---|---
`migrations`|Generates the migration class|`Shomisha\Crudly\Developers\Migration\MigrationDeveloper`
`migrations.up-method`|Generates the migration up method|`Shomisha\Crudly\Developers\Migration\UpMethodDeveloper`
`migrations.fields`|Generates the fields the migration creates|`Shomisha\Crudly\Developers\Migration\MigrationFieldsDeveloper`
`migrations.down-method`|Generates the migration down method|`Shomisha\Crudly\Developers\Migration\DownMethodDeveloper`
`model`|Generates the model|`Shomisha\Crudly\Developers\Model\ModelDeveloper`
`model.soft-deletion`|Generates the model soft deletion code|`Shomisha\Crudly\Developers\Model\SoftDeletionDeveloper`
`model.casts`|Generates the model `$casts` property|`Shomisha\Crudly\Developers\Model\CastsDeveloper`
`model.relationships`|Generates the model relationship methods|`Shomisha\Crudly\Developers\Model\RelationshipDeveloper`
`policy`|Generates the policy|`Shomisha\Crudly\Developers\Crud\PolicyDeveloper`
`web.form-request`|Generates the web form request|`Shomisha\Crudly\Developers\Crud\Web\FormRequest\WebFormRequestDeveloper`
`web.form-request.methods.authorize`|Generates the authorize method in the web form request|`Shomisha\Crudly\Developers\NullMethodDeveloper`
`web.form-request.methods.rules`|Generates the rules method in the web form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\FormRequest\Rules\RulesMethodDeveloper`
`web.form-request.methods.rules.special`|Generates special rules in the web form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\FormRequest\Rules\SpecialRulesDeveloper`
`web.form-request.methods.rules.validation`|Generate basic rules in the web form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Validation\PropertyValidationRulesDeveloper`
`web.controller`|Generates the web controller|`Shomisha\Crudly\Developers\Crud\Web\CrudControllerDeveloper`
`web.controller.index`|Generates the web controller index method|`Shomisha\Crudly\Developers\Crud\Web\Index\IndexDeveloper`
`web.controller.index.arguments`|Generates the arguments for the web index method|
`web.controller.index.load`|Generates the code for loading entities within the web index method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.index.authorization`|Generates the code for running authorization inside the web index method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.index.main`|Generates the main code of the web index method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Load\PaginateDeveloper`
`web.controller.index.response`|Generates the code returning the web index method response|`Shomisha\Crudly\Developers\Crud\Web\Index\ResponseDeveloper`
`web.controller.show`|Generates the web controller show method|`Shomisha\Crudly\Developers\Crud\Web\Show\ShowDeveloper`
`web.controller.show.arguments`|Generates the arguments for the web show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`web.controller.show.load`|Generates the code for loading entities within the web index method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.show.authorization`|Generates the code for running authorization inside the web show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.show.main`|Generates the main code of the web show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\LoadRelationshipsDeveloper`
`web.controller.show.response`|Generates the code returning the web show method response|`Shomisha\Crudly\Developers\Crud\Web\Show\ResponseDeveloper`
`web.controller.create`|Generates the web create method|`Shomisha\Crudly\Developers\Crud\Web\Create\CreateDeveloper`
`web.controller.create.arguments`|Generates the arguments for the web create method|
`web.controller.create.load`|Generates the code for loading entities within the web create method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.create.authorization`|Generates the code for running authorization within the web create method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.create.main`|Generates the main code of the web create method|`Shomisha\Crudly\Developers\Crud\Web\Create\InstantiatePlaceholderAndLoadDependencies`
`web.controller.create.main.instantiate`|Generates the code for creating a new model instance|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InstantiateDeveloper`
`web.controller.create.main.load-dependencies`|Generates the code for loading all entities needed to display the create page|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\LoadDependenciesDeveloper`
`web.controller.create.response`|Generates the code returning the web create method response|`Shomisha\Crudly\Developers\Crud\Web\Create\ResponseDeveloper`
`web.controller.store`|Generates the web store method|`Shomisha\Crudly\Developers\Crud\Web\Store\StoreDeveloper`
`web.controller.store.arguments`|Generates the arguments for the web store method|`Shomisha\Crudly\Developers\Crud\Web\Store\FormRequestArgumentDeveloper`
`web.controller.store.load`|Generates the code for loading entities inside the web store method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.store.authorization`|Generates the code for running authorization within the web store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.store.main`|Generates the main code of the web store method|`Shomisha\Crudly\Developers\Crud\Web\Store\ValidateFillAndSaveDeveloper`
`web.controller.store.main.validate`|Generates the code for validating input inside the web store method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.store.main.instantiate`|Generates the code for creating a new model instance insite the web store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InstantiateDeveloper`
`web.controller.store.main.fill`|Generates the code for filling the newly created model instance within the web store method|`Shomisha\Crudly\Developers\Crud\Web\Store\Fill\FillFieldsSeparatelyDeveloper`
`web.controller.store.main.save`|Generates the code for saving the newly created and filled model instance inside the web store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`web.controller.store.response`|Generates the code returning the web store method response|`Shomisha\Crudly\Developers\Crud\Web\Store\ResponseDeveloper`
`web.controller.edit`|Generates the web edit method|`Shomisha\Crudly\Developers\Crud\Web\Edit\EditDeveloper`
`web.controller.edit.arguments`|Generates the arguments for the web edit method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`web.controller.edit.load`|Generates the code for loading entities within the web edit method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.edit.authorization`|Generates the code for running authorization within the web edit method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.edit.main`|Generates the main code of the web edit method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\LoadDependenciesDeveloper`
`web.controller.edit.response`|Generates the code returning the response of the web edit method|`Shomisha\Crudly\Developers\Crud\Web\Edit\ResponseDeveloper`
`web.controller.update`|Generates the web update method|`Shomisha\Crudly\Developers\Crud\Web\Update\UpdateDeveloper`
`web.controller.update.arguments`|Generates the arguments for the web update method|`Shomisha\Crudly\Developers\Crud\Web\Store\FormRequestArgumentDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`web.controller.update.load`|Generates the code for loading entities inside the web update method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.update.authorization`|Generates the code for running authorization inside the web update method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.update.main`|Generates the main code of the web update method|`Shomisha\Crudly\Developers\Crud\Web\Update\ValidateFillAndUpdateDeveloper`
`web.controller.update.main.validate`|Generates the code for validating input inside the web update method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.update.main.fill`|Generates the code for filling the model inside the web update method|`Shomisha\Crudly\Developers\Crud\Web\Store\Fill\FillFieldsSeparatelyDeveloper`
`web.controller.update.main.update`|Generates the code for persisting the updated model within the web update method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`web.controller.update.response`|Generates the code returning the web update method response|`Shomisha\Crudly\Developers\Crud\Web\Update\ResponseDeveloper`
`web.controller.destroy`|Generates the web update method|`Shomisha\Crudly\Developers\Crud\Web\Destroy\DestroyDeveloper`
`web.controller.destroy.arguments`|Generates the arguments for the web destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`web.controller.destroy.load`|Generates the code for loading entities within the web destroy method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.destroy.authorization`|Generates the code for runnning authorization within the web destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.destroy.main`|Generates the main code of the web destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`web.controller.destroy.response`|Generates the code returning the web destroy method response|`Shomisha\Crudly\Developers\Crud\Web\Destroy\ResponseDeveloper`
`web.controller.force-delete`|Generates the web force delete method|`Shomisha\Crudly\Developers\Crud\Web\ForceDelete\ForceDeleteDeveloper`
`web.controller.force-delete.arguments`|Generates the arguments for the web force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`web.controller.force-delete.load`|Generates the code for loading entities within the web force delete method|`Shomisha\Crudly\Developers\NullDeveloper`
`web.controller.force-delete.authorization`|Generates the code for running authorization within the web force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.force-delete.main`|Generates the main code of the web force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`web.controller.force-delete.response`|Generates the code returning the response of the web force delete method|`Shomisha\Crudly\Developers\Crud\Web\ForceDelete\ResponseDeveloper`
`web.controller.restore`|Generates the web restore method|`Shomisha\Crudly\Developers\Crud\Web\Restore\RestoreDeveloper`
`web.controller.restore.arguments`|Generates the arguments for the web restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ModelKeyArgumentDeveloper`
`web.controller.restore.load`|Generates the code for loading entities inside the web restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Load\LoadByPrimaryKeyDeveloper`
`web.controller.restore.authorization`|Generates code for running authorization within the web restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`web.controller.restore.main`|Generates the main code of the web restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`web.controller.restore.response`|Generates the code returning the web restore method response|`Shomisha\Crudly\Developers\Crud\Web\Restore\ResponseDeveloper`
`api.form-request`|Generates the API form request|`Shomisha\Crudly\Developers\Crud\Api\FormRequest\ApiFormRequestDeveloper`
`api.form-request.methods.authorize`|Generates the authorize method in the API form request|`Shomisha\Crudly\Developers\NullMethodDeveloper`
`api.form-request.methods.rules`|Generates the rules method in the API form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\FormRequest\Rules\RulesMethodDeveloper`
`api.form-request.methods.rules.special`|Generates special rules in the API form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\FormRequest\Rules\SpecialRulesDeveloper`
`api.form-request.methods.rules.validation`|Generate basic rules in the API form request|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Validation\PropertyValidationRulesDeveloper`
`api.resource`|Generates the API resource|`Shomisha\Crudly\Developers\Crud\Api\Resource\ApiResourceDeveloper`
`api.resource.to-array-method`|Generates the API resource `toArray` method|`Shomisha\Crudly\Developers\Crud\Api\Resource\ToArrayMethodDeveloper`
`api.resource.property-resource-mapping`|Generates the model to API resource property mappings|`Shomisha\Crudly\Developers\Crud\Api\Resource\PropertyResourceMappingDeveloper`
`api.controller`|Generates the API controller|`Shomisha\Crudly\Developers\Crud\Api\CrudControllerDeveloper`
`api.controller.index`|Generates the API controller index method|`Shomisha\Crudly\Developers\Crud\Api\Index\IndexDeveloper`
`api.controller.index.arguments`|Generates the arguments for the API index method|
`api.controller.index.load`|Generates the code for loading entities within the API index method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.index.authorization`|Generates the code for running authorization within the API index method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.index.main`|Generates the main code of the API index method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Load\PaginateDeveloper`
`api.controller.index.response`|Generates the code returning the API index method response|`Shomisha\Crudly\Developers\Crud\Api\Index\ResponseDeveloper`
`api.controller.show`|Generates the API controller show method|`Shomisha\Crudly\Developers\Crud\Api\Show\ShowDeveloper`
`api.controller.show.arguments`|Generates the arguments for the API show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`api.controller.show.load`|Generates the code for loading entities inside the API show method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.show.authorization`|Generates the code for running authorization within the API show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.show.main`|Generates the main code of the API show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\LoadRelationshipsDeveloper`
`api.controller.show.response`|Generates the code returning the response of the API show method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnSingleResourceDeveloper`
`api.controller.store`|Generates the API store method|`Shomisha\Crudly\Developers\Crud\Api\Store\StoreDeveloper`
`api.controller.store.arguments`|Generates the arguments for the API store method|`Shomisha\Crudly\Developers\Crud\Web\Store\FormRequestArgumentDeveloper`
`api.controller.store.load`|Generates the code for loading entities inside the API store method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.store.authorization`|Generates the code for running authorization inside the API store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.store.main`|Generates the main code of the API store method|`Shomisha\Crudly\Developers\Crud\Api\Store\InstantiateFillAndSaveDeveloper`
`api.controller.store.main.validate`|Generates the code for validating input inside the API store method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.store.main.instantiate`|Generates the code for creating a new model instance inside the API store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InstantiateDeveloper`
`api.controller.store.main.fill`|Generates the code for filling the newly created model instance inside the API store method|`Shomisha\Crudly\Developers\Crud\Web\Store\Fill\FillFieldsSeparatelyDeveloper`
`api.controller.store.main.save`|Generates the code for saving the newly created model instance inside the API store method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`api.controller.store.response`|Generates the code returning the API store method response|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnSingleResourceDeveloper`
`api.controller.update`|Generates the API update method|`Shomisha\Crudly\Developers\Crud\Api\Update\UpdateDeveloper`
`api.controller.update.arguments`|Generates the arguments for the API update method|`Shomisha\Crudly\Developers\Crud\Web\Store\FormRequestArgumentDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`api.controller.update.load`|Generates the code for loading entities inside the API update method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.update.authorization`|Generates the code for running authorization within the API update method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.update.main`|Generates the main code of the API update method|`Shomisha\Crudly\Developers\Crud\Web\Update\ValidateFillAndUpdateDeveloper`
`api.controller.update.main.validate`|Generates the code for validating input inside the API update method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.update.main.fill`|Generates the code for filling the model inside the API update method|`Shomisha\Crudly\Developers\Crud\Web\Store\Fill\FillFieldsSeparatelyDeveloper`
`api.controller.update.main.update`|Generates the code for persisting changes inside the API update method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`api.controller.update.response`|Generates the code returning the API update method response|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnNoContentDeveloper`
`api.controller.destroy`|Generates the API controller destroy method|`Shomisha\Crudly\Developers\Crud\Api\Destroy\DestroyDeveloper`
`api.controller.destroy.arguments`|Generates the arguments for the API destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`api.controller.destroy.load`|Generates the code for loading entities inside the API destroy method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.destroy.authorization`|Generates the code for running authorization within the API destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.destroy.main`|Generates the main code of the API destroy method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`api.controller.destroy.response`|Generates the code returning the API destroy method response|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnNoContentDeveloper`
`api.controller.force-delete`|Generates the API force delete method|`Shomisha\Crudly\Developers\Crud\Api\ForceDelete\ForceDeleteDeveloper`
`api.controller.force-delete.arguments`|Generates the arguments for the API force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ImplicitBindArgumentsDeveloper`
`api.controller.force-delete.load`|Generates the code for loading entities within the API force delete method|`Shomisha\Crudly\Developers\NullDeveloper`
`api.controller.force-delete.authorization`|Generates the code for running authorization within the API force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.force-delete.main`|Generates the main code of the API force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`api.controller.force-delete.response`|Generates the code returning the response of the API force delete method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnNoContentDeveloper`
`api.controller.restore`|Generates the API restore method|`Shomisha\Crudly\Developers\Crud\Api\Restore\RestoreDeveloper`
`api.controller.restore.arguments`|Generates the arguments for the API restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ModelKeyArgumentDeveloper`
`api.controller.restore.load`|Generates the code for loading entities inside the API restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Load\LoadByPrimaryKeyDeveloper`
`api.controller.restore.authorization`|Generates code for running authorization within the API restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeAuthorizationDeveloper`
`api.controller.restore.main`|Generates the main code of the API restore method|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\InvokeModelMethodDeveloper`
`api.controller.restore.response`|Generates the code returning the API restore method response|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\ReturnNoContentDeveloper`
`factory`|Generates the model factory|`Shomisha\Crudly\Developers\Factory\FactoryClassDeveloper`
`factory.model-property`|Generates the `$model` property within the factory class|`Shomisha\Crudly\Developers\Factory\FactoryModelPropertyDeveloper`
`factory.definition-method`|Generates the `definition()` method within the factory|`Shomisha\Crudly\Developers\Factory\DefinitionMethodDeveloper`
`factory.definition-fields`|Generates the fields the `definition()` method returns|`Shomisha\Crudly\Developers\Factory\FactoryDefinitionFieldDeveloper`
`web.tests`|Generates the web CRUD test class|`Shomisha\Crudly\Developers\Tests\Web\WebTestsDeveloper`
`web.tests.helpers`|Generates the web CRUD test helper methods|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\AuthenticateUserMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataMethodDeveloper`
`web.tests.helpers.routes`|Generates route getter methods for web CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetIndexRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetShowRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetCreateRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetStoreRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetEditRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetUpdateRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetDestroyRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetForceDeleteRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetRestoreRouteMethodDeveloper`
`web.tests.helpers.authorization`|Generates authorization methods for web CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\AuthorizeUserMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\DeauthorizeUserMethodDeveloper`
`web.tests.helpers.invalid-data-provider`|Generates the invalid data provider for web CRUD tests|`Shomisha\Crudly\Developers\Tests\Web\Methods\InvalidDataProviderDeveloper`
`web.tests.helpers.get-data.special`|Generates special values for the invalid data provider method for web CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataSpecialDefaultsDeveloper`
`web.tests.helpers.get-data.prime`|Generates prime values for the invalid data provider method for web CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataPrimeDefaultsDeveloper`
`web.tests.index`|Generates the index happy path web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Index\IndexTestDeveloper`
`web.tests.index.arrange`|Generates the arrange phase of the index happy path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateMultipleModelInstances`
`web.tests.index.act`|Generates the act phase of the index happy path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetIndexRouteDeveloper`
`web.tests.index.assert`|Generates the assert phase of the index happy path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseSuccessfulDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertViewIsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\GetModelIdsFromResponseDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseModelIdsCountSameAsModels`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertAllModelIdsPresentDeveloper`
`web.tests.index.unauthorized`|Generates the unauthorized index access web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Index\UnauthorizedIndexTestDeveloper`
`web.tests.index.unauthorized.arrange`|Generates the arrange phase of the unauthorized index access web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`
`web.tests.index.unauthorized.act`|Generates the act phase of the unauthorized index access web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetIndexRouteDeveloper`
`web.tests.index.unauthorized.assert`|Generates the assert phase of the unauthorized index access web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`web.tests.index.missing-soft-deleted`|Generates the index is missing soft deleted models web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Index\IndexWillNotContainSoftDeletedModelsTestDeveloper`
`web.tests.index.missing-soft-deleted.arrange`|Generates the arrange phase of the index is missing soft deleted models path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateMultipleModelInstances`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSoftDeletedInstance`
`web.tests.index.missing-soft-deleted.act`|Generates the act phase of the index is missing soft deleted models path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetIndexRouteDeveloper`
`web.tests.index.missing-soft-deleted.assert`|Generates the assert phase of the index is missing soft deleted models path web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseSuccessfulDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertViewIsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\GetModelIdsFromResponseDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseModelsMissingSingularModel`
`web.tests.show`|Implements the show single model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Show\ShowTestDeveloper`
`web.tests.show.arrange`|Generates the arrange phase of the show single model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.show.act`|Generates the act phase of the show single model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetShowRouteDeveloper`
`web.tests.show.assert`|Generates the assert phase of the show single model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseSuccessfulDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertViewIsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseModelIsTestModel`
`web.tests.show.unauthorized`|Implements the unauthorized access to the show single mode page web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Show\UnauthorizedShowTestDeveloper`
`web.tests.show.unauthorized.arrange`|Generates the arrange phase of the unauthorized access to the show single model route web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.show.unauthorized.act`|Generates the act phase of the unauthorized access to the show single model route web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetShowRouteDeveloper`
`web.tests.show.unauthorized.assert`|Generates the assert phase of the unauthorized access to the show single model route web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`web.tests.create`|Implements the visit the create model page web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Create\CreateTestDeveloper`
`web.tests.create.arrange`|Generates the arrange phase of the visit the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`
`web.tests.create.act`|Generates the act phase of the visit the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\LoadCreatePageDeveloper`
`web.tests.create.assert`|Generates the assert phase of the visit the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseSuccessfulDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertViewIsDeveloper`
`web.tests.create.unauthorized`|Generates the unauthorized access to the visit the create model page web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Create\UnauthorizedCreateTestDeveloper`
`web.tests.create.unauthorized.arrange`|Generates the arrange phase of the unauthorized access to the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`
`web.tests.create.unauthorized.act`|Generates the act phase of the unauthorized access to the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\LoadCreatePageDeveloper`
`web.tests.create.unauthorized.assert`|Generates the assert phase of the unauthorized access to the create model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`web.tests.store`|Generates the store new model web test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Store\StoreTestDeveloper`
`web.tests.store.arrange`|Generates the arrange phase of the store new model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`web.tests.store.act`|Generates the act phase of the store new model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteDeveloper`
`web.tests.store.assert`|Generates the assert phase of the store new model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasSuccessDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseContainsNewModel`
`web.tests.store.invalid`|Generates the cannot store model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Store\InvalidStoreTestDeveloper`
`web.tests.store.invalid.arrange`|Generates the arrange phase of the cannot store model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithInvalidOverrideDeveloper`
`web.tests.store.invalid.act`|Generates the act phase of the cannot store model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteFromIndexRouteDeveloper`
`web.tests.store.invalid.assert`|Generates the assert phase of the cannot store model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasFieldErrorDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseHasNoModels`
`web.tests.store.unauthorized`|Generates the unauthorized store new model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Store\UnauthorizedStoreTestDeveloper`
`web.tests.store.unauthorized.arrange`|Generates the arrange phase of the unauthorized store new mode web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithoutOverrideDeveloper`
`web.tests.store.unauthorized.act`|Generates the act phase of the unauthorized store new mode web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteDeveloper`
`web.tests.store.unauthorized.assert`|Generates the assert phase of the unauthorized store new mode web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseHasNoModels`
`web.tests.edit`|Generates the visit the edit model page web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Edit\EditTestDeveloper`
`web.tests.edit.arrange`|Generates the arrange phase of the visit the edit model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.edit.act`|Generates the act phase of the visit the edit model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\LoadEditPageDeveloper`
`web.tests.edit.assert`|Generates the assert phase of the visit the edit model page web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseSuccessfulDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertViewIsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseModelIsTestModel`
`web.tests.edit.unauthorized`|Generates the unauthorized edit model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Edit\UnauthorizedEditTestDeveloper`
`web.tests.edit.unauthorized.arrange`|Generates the arrange phase of the unauthorized edit model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.edit.unauthorized.act`|Generates the act phase of the unauthorized edit model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\LoadEditPageDeveloper`
`web.tests.edit.unauthorized.assert`|Generates the assert phase of the unauthorized edit model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`web.tests.update`|Generates the update model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Update\UpdateTestDeveloper`
`web.tests.update.arrange`|Generates the arrange phase of the update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`web.tests.update.act`|Generates the act phase of the update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteDeveloper`
`web.tests.update.assert`|Generates the assert phase of the update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasSuccessDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelUpdatedWithNewValuesDeveloper`
`api.tests.update.invalid`|Generates the cannot update model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Update\InvalidUpdateTestDeveloper`
`api.tests.update.invalid.arrange`|Generates the arrange phase of the cannot update model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithInvalidOverrideDeveloper`
`api.tests.update.invalid.act`|Generates the act phase of the cannot update model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteDeveloper`
`api.tests.update.invalid.assert`|Generates the assert phase of the cannot update model using invalid data web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertJsonHasFieldErrorDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelHasOldValuesDeveloper`
`api.tests.update.unauthorized`|Generates the unauthorized update model web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Update\UnauthorizedUpdateTestDeveloper`
`api.tests.update.unauthorized.arrange`|Generates the arrange phase of the unauthorized update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`api.tests.update.unauthorized.act`|Generates the act phase of the unauthorized update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteDeveloper`
`api.tests.update.unauthorized.assert`|Generates the assert phase of the unauthorized update model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelHasOldValuesDeveloper`
`api.tests.destroy`|Generates the delete model web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Destroy\DestroyTestDeveloper`
`api.tests.destroy.arrange`|Generates the arrange phase of the delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.destroy.act`|Generates the act phase of the delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteDestroyRouteDeveloper`
`api.tests.destroy.assert`|Generates the assert phase of the delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelDeletedDeveloper`
`api.tests.destroy.unauthorized`|Generates the unauthorized delete model web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Destroy\UnauthorizedDestroyTestDeveloper`
`api.tests.destroy.unauthorized.arrange`|Generates the arrange phase of the unauthorized delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.destroy.unauthorized.act`|Generates the act phase of the unauthorized delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteDestroyRouteDeveloper`
`api.tests.destroy.unauthorized.assert`|Generates the assert phase of the unauthorized delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelNotDeletedDeveloper`
`api.tests.force-delete`|Generates the force delete model web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\ForceDelete\ForceDeleteTestDeveloper`
`api.tests.force-delete.arrange`|Generates the arrange phase of the force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.force-delete.act`|Generates the act phase of the force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteForceDeleteRouteDeveloper`
`api.tests.force-delete.assert`|Generates the assert phase of the force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseMissingModelDeveloper`
`api.tests.force-delete.unauthorized`|Generates the unauthorized force delete model web CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\ForceDelete\UnauthorizedForceDeleteTestDeveloper`
`api.tests.force-delete.unauthorized.arrange`|Generates the arrange phase of the unauthorized force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.force-delete.unauthorized.act`|Generates the act phase of the unauthorized force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteForceDeleteRouteDeveloper`
`api.tests.force-delete.unauthorized.assert`|Generates the assert phase of the unauthorized force delete model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNull`
`web.tests.restore`|Generates the restore model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Restore\RestoreTestDeveloper`
`web.tests.restore.arrange`|Generates the arrange phase of the restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSoftDeletedInstance`
`web.tests.restore.act`|Generates the act phase of the restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PatchRestoreRouteDeveloper`
`web.tests.restore.assert`|Generates the assert phase of the restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasSuccessDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNull`
`web.tests.restore.unauthorized`|Generates the unauthorized restore model web CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Restore\UnauthorizedRestoreTestDeveloper`
`web.tests.restore.unauthorized.arrange`|Generates the arrange phase of the unauthorized restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSoftDeletedInstance`
`web.tests.restore.unauthorized.act`|Generates the act phase of the unauthorized restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PatchRestoreRouteDeveloper`
`web.tests.restore.unauthorized.assert`|Generates the assert phase of the unauthorized restore model web CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNotNull`
`api.tests`|Generates the API CRUD test class|`Shomisha\Crudly\Developers\Tests\Api\ApiTestsDeveloper`
`api.tests.helpers`|Generates the API CRUD test helper methods|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\AuthenticateUserMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataMethodDeveloper`
`api.tests.helpers.authorization`|Generates the API CRUD test authorization helper methods|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\AuthorizeUserMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\DeauthorizeUserMethodDeveloper`
`api.tests.helpers.routes`|Generates the API CRUD test route getter methods|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetIndexRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetShowRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetStoreRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetUpdateRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetDestroyRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetForceDeleteRouteMethodDeveloper`, `Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\RouteGetters\GetRestoreRouteMethodDeveloper`
`api.tests.helpers.invalid-data-provider`|Generates the invalid data provider for API CRUD tests|`Shomisha\Crudly\Developers\Tests\Web\Methods\InvalidDataProviderDeveloper`
`api.tests.helpers.get-data.special`|Generates special values for the invalid data provider method for API CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataSpecialDefaultsDeveloper`
`api.tests.helpers.get-data.prime`|Generates prime values for the invalid data provider method for API CRUD tests|`Shomisha\Crudly\Developers\Tests\HelperMethodDevelopers\GetModelDataPrimeDefaultsDeveloper`
`api.tests.index`|Generates the index happy path API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Index\IndexTestDeveloper`
`api.tests.index.arrange`|Generates the arrange phase of the index happy path API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateMultipleModelInstances`
`api.tests.index.act`|Generates the act phase of the index happy path API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetIndexRouteDeveloper`
`api.tests.index.assert`|Generates the assert phase of the index happy path API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\GetModelIdsFromJsonDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseModelIdsCountSameAsModels`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertJsonResponseContainsAllModels`
`api.tests.index.unauthorized`|Generates the unauthorized index access API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Index\UnauthorizedIndexTestDeveloper`
`api.tests.index.unauthorized.arrange`|Generates the arrange phase of the unauthorized index access API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`
`api.tests.index.unauthorized.act`|Generates the act phase of the unauthorized index access API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetIndexRouteDeveloper`
`api.tests.index.unauthorized.assert`|Generates the assert phase of the unauthorized index access API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`api.tests.show`|Generates the show single model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Show\ShowTestDeveloper`
`api.tests.show.arrange`|Generates the arrange phase of the show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.show.act`|Generates the act phase of the show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetShowRouteDeveloper`
`api.tests.show.assert`|Generates the assert phase of the show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelIsJsonModel`
`api.tests.show.unauthorized`|Generates the unauthorized show single model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Show\UnauthorizedShowTestDeveloper`
`api.tests.show.unauthorized.arrange`|Generates the arrange phase of the unauthorized show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`api.tests.show.unauthorized.act`|Generates the act phase of the unauthorized show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\GetShowRouteDeveloper`
`api.tests.show.unauthorized.assert`|Generates the assert phase of the unauthorized show single model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`
`api.tests.store`|Generates the store model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Store\StoreTestDeveloper`
`api.tests.store.arrange`|Generates the arrange phase of the store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`api.tests.store.act`|Generates the act phase of the store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteDeveloper`
`api.tests.store.assert`|Generates the assert phase of the store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseContainsNewModel`
`api.tests.store.invalid`|Generates the cannot store model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Store\InvalidStoreTestDeveloper`
`api.tests.store.invalid.arrange`|Generates the arrange phase of the cannot store model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithInvalidOverrideDeveloper`
`api.tests.store.invalid.act`|Generates the act phase of the cannot store model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteDeveloper`
`api.tests.store.invalid.assert`|Generates the assert phase of the cannot store model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertJsonHasFieldErrorDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseHasNoModels`
`api.tests.store.unauthorized`|Generates the unauthorized store model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Store\UnauthorizedStoreTestDeveloper`
`api.tests.store.unauthorized.arrange`|Generates the arrange phase of the unauthorized store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`api.tests.store.unauthorized.act`|Generates the act phase of the unauthorized store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PostDataToStoreRouteDeveloper`
`api.tests.store.unauthorized.assert`|Generates the assert phase of the unauthorized store model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseHasNoModels`
`api.tests.update`|Generates the update model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Update\UpdateTestDeveloper`
`api.tests.update.arrange`|Generates the arrange phase of the update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`api.tests.update.act`|Generates the act phase of the update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteDeveloper`
`api.tests.update.assert`|Generates the assert phase of the update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelUpdatedWithNewValuesDeveloper`
`web.tests.update.invalid`|Generates the cannot update model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Update\InvalidUpdateTestDeveloper`
`web.tests.update.invalid.arrange`|Generates the arrange phase of the cannot update model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithInvalidOverrideDeveloper`
`web.tests.update.invalid.act`|Generates the act phase of the cannot update model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteFromIndexRouteDeveloper`
`web.tests.update.invalid.assert`|Generates the assert phase of the cannot update model using invalid data API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasFieldErrorDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelHasOldValuesDeveloper`
`web.tests.update.unauthorized`|Generates the unauthorized update model API CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Update\UnauthorizedUpdateTestDeveloper`
`web.tests.update.unauthorized.arrange`|Generates the arrange phase of the unauthorized update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateModelWithOldDefaultsDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\TestData\GetDataWithNewDefaultsDeveloper`
`web.tests.update.unauthorized.act`|Generates the act phase of the unauthorized update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PutDataToUpdateRouteDeveloper`
`web.tests.update.unauthorized.assert`|Generates the assert phase of the unauthorized update model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelHasOldValuesDeveloper`
`web.tests.destroy`|Generates the delete model API CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Destroy\DestroyTestDeveloper`
`web.tests.destroy.arrange`|Generates the arrange phase of the delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.destroy.act`|Generates the act phase of the delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteDestroyRouteDeveloper`
`web.tests.destroy.assert`|Generates the assert phase of the delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasSuccessDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelDeletedDeveloper`
`web.tests.destroy.unauthorized`|Generates the unauthorized delete model API CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\Destroy\UnauthorizedDestroyTestDeveloper`
`web.tests.destroy.unauthorized.arrange`|Generates the arrange phase of the unauthorized delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.destroy.unauthorized.act`|Generates the act phase of the unauthorized delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteDestroyRouteDeveloper`
`web.tests.destroy.unauthorized.assert`|Generates the assert phase of the unauthorized delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertModelNotDeletedDeveloper`
`web.tests.force-delete`|Generates the force delete model API CRUD test|`Shomisha\Crudly\Developers\Tests\Web\Methods\ForceDelete\ForceDeleteTestDeveloper`
`web.tests.force-delete.arrange`|Generates the arrange phase of the force delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.force-delete.act`|Generates the act phase of the force delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteForceDeleteRouteDeveloper`
`web.tests.force-delete.assert`|Generates the assert phase of the force delete model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertRedirectToIndexDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSessionHasSuccessDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseMissingModelDeveloper`
`web.tests.force-delete.unauthorized`|Generates the unauthorized force delete model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\ForceDelete\UnauthorizedForceDeleteTestDeveloper`
`web.tests.force-delete.unauthorized.arrange`|Generates the arrange phase of the unauthorized force delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSingleModelInstance`
`web.tests.force-delete.unauthorized.act`|Generates the act phase of the unauthorized force delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\DeleteForceDeleteRouteDeveloper`
`web.tests.force-delete.unauthorized.assert`|Generates the assert phase of the unauthorized force delete API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNull`
`api.tests.restore`|Generates the restore model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Restore\RestoreTestDeveloper`
`api.tests.restore.arrange`|Generates the arrange phase of the restore model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndAuthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSoftDeletedInstance`
`api.tests.restore.act`|Generates the act phase of the restore model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PatchRestoreRouteDeveloper`
`api.tests.restore.assert`|Generates the assert phase of the restore model API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseStatusDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNull`
`api.tests.restore.unauthorized`|Generates the unauthorized restore model API CRUD test|`Shomisha\Crudly\Developers\Tests\Api\Methods\Restore\UnauthorizedRestoreTestDeveloper`
`api.tests.restore.unauthorized.arrange`|Generates the arrange phase of the unauthorized restore API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\AuthenticateAndDeauthorizeUserDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Factory\CreateSoftDeletedInstance`
`api.tests.restore.unauthorized.act`|Generates the act phase of the unauthorized restore API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Requests\PatchRestoreRouteDeveloper`
`api.tests.restore.unauthorized.assert`|Generates the assert phase of the unauthorized restore API CRUD test|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertResponseForbiddenDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`, `Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNotNull`
`partials.crud.fill-field`|Generates the line filling a single model property|`Shomisha\Crudly\Developers\Crud\Web\Store\Fill\FillFieldUsingRequestInputDeveloper`
`partials.tests.authenticate-user`|Generates the code that authenticates a test user within tests|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\InvokeCreateAndAuthenticateUserDeveloper`
`partials.tests.authorize-user`|Generates the code that authorizes a test user within tests|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\InvokeAuthorizeUserDeveloper`
`partials.tests.deauthorize-user`|Generates the code that deauthorizes a test user within tests|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Authentication\InvokeDeauthorizeUserDeveloper`
`partials.tests.refresh-model`|Generates the code that refreshes a single model instance within tests|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\RefreshModelDeveloper`
`partials.tests.assert-soft-deleted`|Generates the code that refreshes a single model instance within tests|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNull`
`partials.tests.assert-not-soft-deleted`|Generates the code that asserts a single model instance is not soft deleted|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertSoftDeletedColumnIsNotNull`
`partials.tests.assert-hard-deleted`|Generates the code that asserts a single model instance is soft deleted|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseMissingModelDeveloper`
`partials.tests.assert-not-hard-deleted`|Generates the code that asserts a single model instance is not hard deleted|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\Assertions\AssertDatabaseHasModelDeveloper`
`partials.tests.get-route`|Generates the code used for specifying which route a test should trigger|`Shomisha\Crudly\Developers\Crud\PartialDevelopers\Tests\GetRouteDeveloper`
