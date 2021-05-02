# Using Crudly

This page provides instructions on installing, configuring and using Crudly.

## Installation

Crudly is a Composer package and can be installed by running the following command:

```bash
composer require shomisha/crudly --dev
```

## Configuration

Crudly is fully capable of running and performing what its supposed to do without the configuration published.
However, if you need to [configure custom developers](https://github.com/shomisha/crudly/wiki/Configuring-Developers), you should publish the configuration file.

In order to do so, you can run the following command:

```bash
php artisan vendor:publish --provider="\Shomisha\Crudly\CrudlyServiceProvider"
```

This will copy the configuration file called `crudly.php` to your `/config` folder.

## Using Crudly

Crudly is a command line tool, which in turn means you use it solely from the console. All you have to do is run the `php artisan crudly:model` command, provide all of the necessary input via the wizard you're prompted and let Crudly generate all of the files you need for you.

Here's what you can expect from the wizard:


```bash
shomisha@shomisha crudly % php artisan crudly:model

 Enter the name of your model:
 > Car

Define model properties:

 Enter property name:
 > id

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > big integer

 Should this field be unsigned? (yes/no) [yes]:
 > 

 Should this field be auto-increment? (yes/no) [yes]:
 > 

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > 

 Should this field be the primary key? (yes/no) [yes]:
 > 

 Should this field be a foreign key? (yes/no) [no]:
 > 

 Do you want to add a model property? (yes/no) [yes]:
 > 

 Enter property name:
 > model

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > string

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > 

 Should this field be a foreign key? (yes/no) [no]:
 > 

 Do you want to add a model property? (yes/no) [yes]:
 > 

 Enter property name:
 > manufacturer_id

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > big integer

 Should this field be unsigned? (yes/no) [no]:
 > yes

 Should this field be auto-increment? (yes/no) [no]:
 > 

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > 

 Should this field be a foreign key? (yes/no) [no]:
 > yes

 Which table should this foreign key point to?:
 > manufacturers

 Which field should this foreign key point to?:
 > id

 Do you want a relationship for this method? (yes/no) [yes]:
 > 

 Enter the name for this relationship:
 > manufacturer

 What should happen on row delete?:
  [0] cascade
  [1] set null
  [2] do nothing
 > 0

 What should happen on row update?:
  [0] cascade
  [1] set null
  [2] do nothing
 > 0

 Do you want to add a model property? (yes/no) [yes]:
 > 

 Enter property name:
 > production_year

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > integer

 Should this field be unsigned? (yes/no) [no]:
 > yes

 Should this field be auto-increment? (yes/no) [no]:
 > 

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > yes

 Should this field be a foreign key? (yes/no) [no]:
 > 

 Do you want to add a model property? (yes/no) [yes]:
 > 

 Enter property name:
 > first_registration_date

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > date

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > yes

 Do you want to add a model property? (yes/no) [yes]:
 > 

 Enter property name:
 > horse_power

 Choose property type:
  [0 ] boolean
  [1 ] string
  [2 ] email
  [3 ] text
  [4 ] integer
  [5 ] big integer
  [6 ] tiny integer
  [7 ] float
  [8 ] date
  [9 ] datetime
  [10] timestamp
  [11] json
 > integer

 Should this field be unsigned? (yes/no) [no]:
 > yes

 Should this field be auto-increment? (yes/no) [no]:
 > 

 Should this field be unique? (yes/no) [no]:
 > 

 Should this field be nullable? (yes/no) [no]:
 > yes

 Should this field be a foreign key? (yes/no) [no]:
 > 

 Do you want to add a model property? (yes/no) [yes]:
 > no

 Do you want soft deletion for this model? (yes/no) [no]:
 > 

 Do you want timestamps for this model? (yes/no) [no]:
 > yes

 Should this model have web pages for CRUD actions? (yes/no) [yes]:
 > 

 Should web CRUD actions be authorized? (yes/no) [yes]:
 >   

 Do you want web CRUD tests? (yes/no) [yes]:
 > 

 Should this model have API endpoints for CRUD actions? (yes/no) [yes]:
 > 

 Should API CRUD endpoints be authorized? (yes/no) [yes]:
 > 

 Do you want API CRUD tests? (yes/no) [yes]:
 > 

shomisha@shomisha crudly % 
```

You can see the code generated by the example above [on this link](https://github.com/shomisha/crudly/tree/chore/examples/Examples/Car). The folder structure present in the example is the same folder structure Crudly would use in real life, just relative to the root of your project. In other words, Crudly follows Laravel conventions for folder structure.

Pay special attention to the [generated policy](https://github.com/shomisha/crudly/blob/chore/examples/Examples/Car/app/Policies/CarPolicy.php) and the generated [web](https://github.com/shomisha/crudly/blob/chore/examples/Examples/Car/tests/Feature/Web/CarTest.php) and [API](https://github.com/shomisha/crudly/blob/chore/examples/Examples/Car/tests/Feature/Api/CarTest.php) tests. Notice how all of the methods inside the policy throw exceptions, and how route getter methods inside test classes throw similar exceptions. The reason generated policies throw exceptions is that there are numerous strategies for developing authorization, and Crudly simply isn't able to guess which approach you use and therefore leaves that part to be done manually. Another thing on this topic that Crudly does not do is register policies, that is another task that needs to be performed manually. 

Furthermore, the tests throw exceptions because Crudly does not register your routes for you. This is due to a design decision similar to the one about policies, Crudly lets you choose the URL's you want your CRUD routes to have.

With all of this in mind, the perfect flow of using Crudly is as follows:

1. Run the command and go through the wizard
2. Register routes that point to the generated controllers
3. Complete the route getter methods inside feature tests
4. Implement the generated policy
5. Register the generated policy
6. Run the generated tests
7. Enjoy rapid development

Of course, a lot of these are optional. If you do not require authorization, then there is no policy to implement and register. In that case, you can skip steps 4 and 5. If you don't want tests, you can skip step 6. All of these depend on the input you provide using the wizard, and you can read more about that in the section below.

### The Crudly Wizard

The Crudly Wizard is a mechanism for you, the user, to provide Crudly with the necessary input for generating your CRUD systems.

The wizard consists of a set of questions about the code you want generated. It is completely dynamic, it lets you add as many properties as you like, and configure those properties in any way you like. After entering the name of the model you want generated, the wizard continues to ask you about the properties your model should have. At the end of configuring each property, you will be prompted if you want to generate a new property. When configuring properties you will be asked whether you want them to be unsigned, unique or nullable. Of course, these questions will only be asked when applicable, i.e. you won't be asked if you want a string to be unsigned.

After completing the part with properties, you will be asked about which systems you want generated. Whether you want to implement web CRUD, whether you want web CRUD to be authorized and if you want automatic tests for web CRUD. The same will be asked for API CRUD. If you choose not to generate web CRUD, you won't be prompted about web CRUD authorization and tests, and they will automatically be skipped during code generation. The same applies for API CRUD systems. Furthermore, if you choose you do not want web nor API authorization, the policy will not be generated. 

Basically, the wizard is completely straight-forward and self-explanatory. When going through it for the first time you'll know what it's doing and understand the questions it's asking merely by reading them. After going through it a few times you will basically become accustomed to it and even know the questions and their order by heart.