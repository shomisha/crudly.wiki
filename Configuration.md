# Configuration

Crudly is completely configurable. What that means is that if you don't like the manner in which something is generated, you are free and able to change it. To understand how to modify the code Crudly generates you need to understand its architecture, and you can do just that by going through this document.

Crudly is composed of `Developer` and `DeveloperManager` classes. `Developer` classes are the ones in charge of actually generating the code, whilst `DeveloperManager` classes are tasked with configuring and instantiating developers.

Developers all have a method called `develop` which is required to return an instance of the `Shomisha\Stubless\Contracts\Code`. [Stubless](https://github.com/shomisha/stubless) is a package for generating PHP source code without using any stubs, and Crudly uses it to to generate all of the classes it generates. If you intend to implement your own developers, be sure to check out the [Stubless docs](https://github.com/shomisha/stubless/wiki) as you will need to use it to implement code generation in your custom developers. All developers have access to an instance of the `DeveloperManager` class that is in charge of them and can use that instance to delegate code generation to other developers.

DeveloperManagers don't have a single method used, however their main task is reading the configuration, matching which developer is configured for which part of the code generation process and finally instantiating and returning that developer.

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
`migrations`|description|default
`migrations.up-method`|description|default
`migrations.fields`|description|default
`migrations.down-method`|description|default
`model`|description|default
`model.soft-deletion`|description|default
`model.casts`|description|default
`model.relationships`|description|default
`policy`|description|default
`web.form-request`|description|default
`web.form-request.methods.authorize`|description|default
`web.form-request.methods.rules`|description|default
`web.form-request.methods.rules.special`|description|default
`web.form-request.methods.rules.validation`|description|default
`web.controller`|description|default
`web.controller.index`|description|default
`web.controller.index.arguments`|description|default
`web.controller.index.load`|description|default
`web.controller.index.authorization`|description|default
`web.controller.index.main`|description|default
`web.controller.index.response`|description|default
`web.controller.show`|description|default
`web.controller.show.arguments`|description|default
`web.controller.show.load`|description|default
`web.controller.show.authorization`|description|default
`web.controller.show.main`|description|default
`web.controller.show.response`|description|default
`web.controller.create`|description|default
`web.controller.create.arguments`|description|default
`web.controller.create.load`|description|default
`web.controller.create.authorization`|description|default
`web.controller.create.main`|description|default
`web.controller.create.main.instantiate`|description|default
`web.controller.create.main.load-dependencies`|description|default
`web.controller.create.response`|description|default
`web.controller.store`|description|default
`web.controller.store.arguments`|description|default
`web.controller.store.load`|description|default
`web.controller.store.authorization`|description|default
`web.controller.store.main`|description|default
`web.controller.store.main.validate`|description|default
`web.controller.store.main.instantiate`|description|default
`web.controller.store.main.fill`|description|default
`web.controller.store.main.save`|description|default
`web.controller.store.response`|description|default
`web.controller.edit`|description|default
`web.controller.edit.arguments`|description|default
`web.controller.edit.load`|description|default
`web.controller.edit.authorization`|description|default
`web.controller.edit.main`|description|default
`web.controller.edit.response`|description|default
`web.controller.update`|description|default
`web.controller.update.arguments`|description|default
`web.controller.update.load`|description|default
`web.controller.update.authorization`|description|default
`web.controller.update.main`|description|default
`web.controller.update.main.validate`|description|default
`web.controller.update.main.fill`|description|default
`web.controller.update.main.update`|description|default
`web.controller.update.response`|description|default
`web.controller.destroy`|description|default
`web.controller.destroy.arguments`|description|default
`web.controller.destroy.load`|description|default
`web.controller.destroy.authorization`|description|default
`web.controller.destroy.main`|description|default
`web.controller.destroy.response`|description|default
`web.controller.force-delete`|description|default
`web.controller.force-delete.arguments`|description|default
`web.controller.force-delete.load`|description|default
`web.controller.force-delete.authorization`|description|default
`web.controller.force-delete.main`|description|default
`web.controller.force-delete.response`|description|default
`web.controller.restore`|description|default
`web.controller.restore.arguments`|description|default
`web.controller.restore.load`|description|default
`web.controller.restore.authorization`|description|default
`web.controller.restore.main`|description|default
`web.controller.restore.response`|description|default
`api.form-request`|description|default
`api.form-request.methods.authorize`|description|default
`api.form-request.methods.rules`|description|default
`api.form-request.methods.rules.special`|description|default
`api.form-request.methods.rules.validation`|description|default
`api.resource`|description|default
`api.resource.to-array-method`|description|default
`api.resource.property-resource-mapping`|description|default
`api.controller`|description|default
`api.controller.index`|description|default
`api.controller.index.arguments`|description|default
`api.controller.index.load`|description|default
`api.controller.index.authorization`|description|default
`api.controller.index.main`|description|default
`api.controller.index.response`|description|default
`api.controller.show`|description|default
`api.controller.show.arguments`|description|default
`api.controller.show.load`|description|default
`api.controller.show.authorization`|description|default
`api.controller.show.main`|description|default
`api.controller.show.response`|description|default
`api.controller.store`|description|default
`api.controller.store.arguments`|description|default
`api.controller.store.load`|description|default
`api.controller.store.authorization`|description|default
`api.controller.store.main`|description|default
`api.controller.store.main.validate`|description|default
`api.controller.store.main.instantiate`|description|default
`api.controller.store.main.fill`|description|default
`api.controller.store.main.save`|description|default
`api.controller.store.response`|description|default
`api.controller.update`|description|default
`api.controller.update.arguments`|description|default
`api.controller.update.load`|description|default
`api.controller.update.authorization`|description|default
`api.controller.update.main`|description|default
`api.controller.update.main.validate`|description|default
`api.controller.update.main.fill`|description|default
`api.controller.update.main.update`|description|default
`api.controller.update.response`|description|default
`api.controller.destroy`|description|default
`api.controller.destroy.arguments`|description|default
`api.controller.destroy.load`|description|default
`api.controller.destroy.authorization`|description|default
`api.controller.destroy.main`|description|default
`api.controller.destroy.response`|description|default
`api.controller.force-delete`|description|default
`api.controller.force-delete.arguments`|description|default
`api.controller.force-delete.load`|description|default
`api.controller.force-delete.authorization`|description|default
`api.controller.force-delete.main`|description|default
`api.controller.force-delete.response`|description|default
`api.controller.restore`|description|default
`api.controller.restore.arguments`|description|default
`api.controller.restore.load`|description|default
`api.controller.restore.authorization`|description|default
`api.controller.restore.main`|description|default
`api.controller.restore.response`|description|default
`factory`|description|default
`factory.model-property`|description|default
`factory.definition-method`|description|default
`factory.definition-fields`|description|default
`web.tests`|description|default
`web.tests.helpers`|description|default
`web.tests.helpers.routes`|description|default
`web.tests.helpers.authorization`|description|default
`web.tests.helpers.invalid-data-provider`|description|default
`web.tests.helpers.get-data.special`|description|default
`web.tests.helpers.get-data.prime`|description|default
`web.tests.index`|description|default
`web.tests.index.arrange`|description|default
`web.tests.index.act`|description|default
`web.tests.index.assert`|description|default
`web.tests.index.unauthorized`|description|default
`web.tests.index.unauthorized.arrange`|description|default
`web.tests.index.unauthorized.act`|description|default
`web.tests.index.unauthorized.assert`|description|default
`web.tests.index.missing-soft-deleted`|description|default
`web.tests.index.missing-soft-deleted.arrange`|description|default
`web.tests.index.missing-soft-deleted.act`|description|default
`web.tests.index.missing-soft-deleted.assert`|description|default
`web.tests.show`|description|default
`web.tests.show.arrange`|description|default
`web.tests.show.act`|description|default
`web.tests.show.assert`|description|default
`web.tests.show.unauthorized`|description|default
`web.tests.show.unauthorized.arrange`|description|default
`web.tests.show.unauthorized.act`|description|default
`web.tests.show.unauthorized.assert`|description|default
`web.tests.create`|description|default
`web.tests.create.arrange`|description|default
`web.tests.create.act`|description|default
`web.tests.create.assert`|description|default
`web.tests.create.unauthorized`|description|default
`web.tests.create.unauthorized.arrange`|description|default
`web.tests.create.unauthorized.act`|description|default
`web.tests.create.unauthorized.assert`|description|default
`web.tests.store`|description|default
`web.tests.store.arrange`|description|default
`web.tests.store.act`|description|default
`web.tests.store.assert`|description|default
`web.tests.store.invalid`|description|default
`web.tests.store.invalid.arrange`|description|default
`web.tests.store.invalid.act`|description|default
`web.tests.store.invalid.assert`|description|default
`web.tests.store.unauthorized`|description|default
`web.tests.store.unauthorized.arrange`|description|default
`web.tests.store.unauthorized.act`|description|default
`web.tests.store.unauthorized.assert`|description|default
`web.tests.edit`|description|default
`web.tests.edit.arrange`|description|default
`web.tests.edit.act`|description|default
`web.tests.edit.assert`|description|default
`web.tests.edit.unauthorized`|description|default
`web.tests.edit.unauthorized.arrange`|description|default
`web.tests.edit.unauthorized.act`|description|default
`web.tests.edit.unauthorized.assert`|description|default
`web.tests.update`|description|default
`web.tests.update.arrange`|description|default
`web.tests.update.act`|description|default
`web.tests.update.assert`|description|default
`api.tests.update.invalid`|description|default
`api.tests.update.invalid.arrange`|description|default
`api.tests.update.invalid.act`|description|default
`api.tests.update.invalid.assert`|description|default
`api.tests.update.unauthorized`|description|default
`api.tests.update.unauthorized.arrange`|description|default
`api.tests.update.unauthorized.act`|description|default
`api.tests.update.unauthorized.assert`|description|default
`api.tests.destroy`|description|default
`api.tests.destroy.arrange`|description|default
`api.tests.destroy.act`|description|default
`api.tests.destroy.assert`|description|default
`api.tests.destroy.unauthorized`|description|default
`api.tests.destroy.unauthorized.arrange`|description|default
`api.tests.destroy.unauthorized.act`|description|default
`api.tests.destroy.unauthorized.assert`|description|default
`api.tests.force-delete`|description|default
`api.tests.force-delete.arrange`|description|default
`api.tests.force-delete.act`|description|default
`api.tests.force-delete.assert`|description|default
`api.tests.force-delete.unauthorized`|description|default
`api.tests.force-delete.unauthorized.arrange`|description|default
`api.tests.force-delete.unauthorized.act`|description|default
`api.tests.force-delete.unauthorized.assert`|description|default
`web.tests.restore`|description|default
`web.tests.restore.arrange`|description|default
`web.tests.restore.act`|description|default
`web.tests.restore.assert`|description|default
`web.tests.restore.unauthorized`|description|default
`web.tests.restore.unauthorized.arrange`|description|default
`web.tests.restore.unauthorized.act`|description|default
`web.tests.restore.unauthorized.assert`|description|default
`api.tests`|description|default
`api.tests.helpers`|description|default
`api.tests.helpers.authorization`|description|default
`api.tests.helpers.routes`|description|default
`api.tests.helpers.invalid-data-provider`|description|default
`api.tests.helpers.get-data.special`|description|default
`api.tests.helpers.get-data.prime`|description|default
`api.tests.index`|description|default
`api.tests.index.arrange`|description|default
`api.tests.index.act`|description|default
`api.tests.index.assert`|description|default
`api.tests.index.unauthorized`|description|default
`api.tests.index.unauthorized.arrange`|description|default
`api.tests.index.unauthorized.act`|description|default
`api.tests.index.unauthorized.assert`|description|default
`api.tests.show`|description|default
`api.tests.show.arrange`|description|default
`api.tests.show.act`|description|default
`api.tests.show.assert`|description|default
`api.tests.show.unauthorized`|description|default
`api.tests.show.unauthorized.arrange`|description|default
`api.tests.show.unauthorized.act`|description|default
`api.tests.show.unauthorized.assert`|description|default
`api.tests.store`|description|default
`api.tests.store.arrange`|description|default
`api.tests.store.act`|description|default
`api.tests.store.assert`|description|default
`api.tests.store.invalid`|description|default
`api.tests.store.invalid.arrange`|description|default
`api.tests.store.invalid.act`|description|default
`api.tests.store.invalid.assert`|description|default
`api.tests.store.unauthorized`|description|default
`api.tests.store.unauthorized.arrange`|description|default
`api.tests.store.unauthorized.act`|description|default
`api.tests.store.unauthorized.assert`|description|default
`api.tests.update`|description|default
`api.tests.update.arrange`|description|default
`api.tests.update.act`|description|default
`api.tests.update.assert`|description|default
`web.tests.update.invalid`|description|default
`web.tests.update.invalid.arrange`|description|default
`web.tests.update.invalid.act`|description|default
`web.tests.update.invalid.assert`|description|default
`web.tests.update.unauthorized`|description|default
`web.tests.update.unauthorized.arrange`|description|default
`web.tests.update.unauthorized.act`|description|default
`web.tests.update.unauthorized.assert`|description|default
`web.tests.destroy`|description|default
`web.tests.destroy.arrange`|description|default
`web.tests.destroy.act`|description|default
`web.tests.destroy.assert`|description|default
`web.tests.destroy.unauthorized`|description|default
`web.tests.destroy.unauthorized.arrange`|description|default
`web.tests.destroy.unauthorized.act`|description|default
`web.tests.destroy.unauthorized.assert`|description|default
`web.tests.force-delete`|description|default
`web.tests.force-delete.arrange`|description|default
`web.tests.force-delete.act`|description|default
`web.tests.force-delete.assert`|description|default
`web.tests.force-delete.unauthorized`|description|default
`web.tests.force-delete.unauthorized.arrange`|description|default
`web.tests.force-delete.unauthorized.act`|description|default
`web.tests.force-delete.unauthorized.assert`|description|default
`api.tests.restore`|description|default
`api.tests.restore.arrange`|description|default
`api.tests.restore.act`|description|default
`api.tests.restore.assert`|description|default
`api.tests.restore.unauthorized`|description|default
`api.tests.restore.unauthorized.arrange`|description|default
`api.tests.restore.unauthorized.act`|description|default
`api.tests.restore.unauthorized.assert`|description|default
`partials.crud.fill-field`|description|default
`partials.tests.authenticate-user`|description|default
`partials.tests.authorize-user`|description|default
`partials.tests.deauthorize-user`|description|default
`partials.tests.refresh-model`|description|default
`partials.tests.assert-soft-deleted`|description|default
`partials.tests.assert-not-soft-deleted`|description|default
`partials.tests.assert-hard-deleted`|description|default
`partials.tests.assert-not-hard-deleted`|description|default
`partials.tests.get-route`|description|default