Introduction
============

The Doctrine Persistence project is a set of shared interfaces and functionality that the different Doctrine
object mappers share. You can use these interfaces and abstract classes to build your own mapper if you don't
want to use the full data mappers provided by Doctrine.

Installation
============

The library can easily be installed with composer.

.. code-block:: sh

    $ composer require doctrine/persistence

Overview
========

The interfaces and functionality in this project evolved from building several different implementations of Doctrine
object mappers. The first implementation was the ORM_ then came the `MongoDB ODM`_. A set of common interfaces were
extracted from both projects and released in the `Doctrine Common`_ project. Over the years, more common functionality
was extracted and eventually moved to this standalone project.
After that, that project was itself split into several projects
including this one.

The following example assumes that your mapper provides a configured
``Doctrine\Persistence\ObjectManager`` instance named ``$objectManager``.

.. code-block:: php

    final class User
    {
        /** @var string */
        private $username;

        public function __construct(string $username)
        {
            $this->username = $username;
        }

        // ...
    }

    $userRepository = $objectManager->getRepository(User::class);

    $newUser = new User('jwage');

    $objectManager->persist($newUser);
    $objectManager->flush();

    $user = $objectManager->find(User::class, 1);

    if ($user !== null) {
        $objectManager->remove($user);
        $objectManager->flush();
    }

    $users = $userRepository->findAll();

To learn more about the full interfaces and functionality continue reading!

Object Manager
==============

The main public interface that an end user will use is the ``Doctrine\Persistence\ObjectManager`` interface.

.. code-block:: php

    namespace Doctrine\Persistence;

    use Doctrine\Persistence\Mapping\ClassMetadata;
    use Doctrine\Persistence\Mapping\ClassMetadataFactory;

    interface ObjectManager
    {
        public function find(string $className, mixed $id): object|null;
        public function persist(object $object): void;
        public function remove(object $object): void;
        public function clear(): void;
        public function detach(object $object): void;
        public function refresh(object $object): void;
        public function flush(): void;
        public function getRepository(string $className): ObjectRepository;
        public function getClassMetadata(string $className): ClassMetadata;
        public function getMetadataFactory(): ClassMetadataFactory;
        public function initializeObject(object $obj): void;
        public function isUninitializedObject(mixed $value): bool;
        public function contains(object $object): bool;
    }

ObjectRepository
================

The object repository is used to retrieve instances of your mapped objects from the mapper.

.. code-block:: php

    namespace Doctrine\Persistence;

    interface ObjectRepository
    {
        public function find($id);
        public function findAll();
        public function findBy(array $criteria, ?array $orderBy = null, $limit = null, $offset = null);
        public function findOneBy(array $criteria);
        public function getClassName();
    }

Mapping
=======

In order for Doctrine to be able to persist your objects to a data store, you have to map the classes and class
properties so they can be properly stored and retrieved while maintaining a consistent state.

ClassMetadata
-------------

.. code-block:: php

    namespace Doctrine\Persistence\Mapping;

    interface ClassMetadata
    {
        public function getName();
        public function getIdentifier();
        public function getReflectionClass();
        public function isIdentifier($fieldName);
        public function hasField($fieldName);
        public function hasAssociation($fieldName);
        public function isSingleValuedAssociation($fieldName);
        public function isCollectionValuedAssociation($fieldName);
        public function getFieldNames();
        public function getIdentifierFieldNames();
        public function getAssociationNames();
        public function getTypeOfField($fieldName);
        public function getAssociationTargetClass($assocName);
        public function isAssociationInverseSide($assocName);
        public function getAssociationMappedByTargetField($assocName);
        public function getIdentifierValues($object);
    }

ClassMetadataFactory
--------------------

The ``Doctrine\Persistence\Mapping\ClassMetadataFactory`` class can be used to manage the instances for each of
your mapped PHP classes.

.. code-block:: php

    namespace Doctrine\Persistence\Mapping;

    interface ClassMetadataFactory
    {
        public function getAllMetadata();
        public function getMetadataFor($className);
        public function hasMetadataFor($className);
        public function setMetadataFor($className, $class); // Deprecated
        public function isTransient($className);
    }

The method ``setMetadataFor()`` is deprecated and should not be used.

Mapping Driver
==============

In order to load ``ClassMetadata`` instances you can use the ``Doctrine\Persistence\Mapping\Driver\MappingDriver``
interface. This is the interface that does the core loading of mapping information from wherever they are stored.
That may be in files, attributes, yaml, xml, etc.

.. code-block:: php

    namespace Doctrine\Persistence\Mapping\Driver;

    use Doctrine\Persistence\Mapping\ClassMetadata;

    interface MappingDriver
    {
        public function loadMetadataForClass($className, ClassMetadata $metadata);
        public function getAllClassNames();
        public function isTransient($className);
    }

The Doctrine Persistence project offers a few base implementations that
make it easy to implement your own XML, Attributes or YAML drivers.

In the following examples, ``$classMetadata`` is an instance of your mapper's
implementation of ``ClassMetadata`` for ``User``. ``ClassMetadata`` itself is
an interface and cannot be instantiated.

FileDriver
----------

The file driver operates in a mode where it loads the mapping files of individual classes on demand. This requires
the user to adhere to the convention of 1 mapping file per class and the file names of the mapping files must
correspond to the full class name, including namespace, with the namespace delimiters '\', replaced by dots '.'.

Extend the ``Doctrine\Persistence\Mapping\Driver\FileDriver`` class to implement your own file driver.
Here is an example JSON file driver implementation.

.. code-block:: php

    use Doctrine\Persistence\Mapping\ClassMetadata;
    use Doctrine\Persistence\Mapping\Driver\FileDriver;

    final class JSONFileDriver extends FileDriver
    {
        public function loadMetadataForClass(string $className, ClassMetadata $metadata): void
        {
            $mappingFileData = $this->getElement($className);

            // use the array of mapping information from the file to populate the $metadata instance
        }

        protected function loadMappingFile(string $file): array
        {
            return json_decode(file_get_contents($file), true);
        }
    }

Now you can use it like the following.

.. code-block:: php

    use Doctrine\Persistence\Mapping\Driver\DefaultFileLocator;

    $fileLocator = new DefaultFileLocator('/path/to/mapping/files', '.json');

    $jsonFileDriver = new JSONFileDriver($fileLocator);

Now if you have a class named ``App\Model\User`` and you can load the mapping information like this.

.. code-block:: php

    use App\Model\User;
    use Doctrine\Persistence\Mapping\ClassMetadata;

    // looks for a file at /path/to/mapping/files/App.Model.User.json
    $jsonFileDriver->loadMetadataForClass(User::class, $classMetadata);


PHPDriver
---------

The PHPDriver includes PHP files which just populate ``ClassMetadata`` instances with plain PHP code.

.. code-block:: php

    use Doctrine\Persistence\Mapping\Driver\PHPDriver;

    $phpDriver = new PHPDriver('/path/to/mapping/files');

Now you can use it like the following:

.. code-block:: php

    use App\Model\User;
    use Doctrine\Persistence\Mapping\ClassMetadata;

    // looks for a PHP file at /path/to/mapping/files/App.Model.User.php
    $phpDriver->loadMetadataForClass(User::class, $classMetadata);

Inside the ``/path/to/mapping/files/App.Model.User.php`` file you can write raw PHP code to populate a ``ClassMetadata``
instance. You will have access to a variable named ``$metadata`` inside the file that you can use to populate the
mapping metadata.

.. code-block:: php

    use App\Model\User;
    use Doctrine\Persistence\Mapping\ClassMetadata;

    return function (ClassMetadata $metadata): void {
        $metadata->name = User::class;

        // ...

    };


StaticPHPDriver
--------------

The StaticPHPDriver calls a static ``loadMetadata()`` method on your model classes where you can manually populate the
``ClassMetadata`` instance.

.. code-block:: php

    use Doctrine\Persistence\Mapping\Driver\StaticPHPDriver;

    $staticPHPDriver = new StaticPHPDriver('/path/to/classes');

    // calls User::loadMetadata() to populate $classMetadata
    $staticPHPDriver->loadMetadataForClass(User::class, $classMetadata);

Your class in ``App\Model\User`` would look like the following.

.. code-block:: php

    namespace App\Model;

    use Doctrine\Persistence\Mapping\ClassMetadata;

    final class User
    {
        // ...

        public static function loadMetadata(ClassMetadata $metadata)
        {
            // populate the $metadata instance
        }
    }

MappingDriverChain
------------------

When several drivers handle different namespaces, register each driver with a
class name prefix. Both ``loadMetadataForClass()`` and ``isTransient()`` use the
first matching prefix in registration order.

For example, the prefix ``App\Entity`` also matches ``App\EntityFoo\User``.
Include the trailing namespace separator to keep the two namespaces distinct:

.. code-block:: php

    use Doctrine\Persistence\Mapping\Driver\MappingDriverChain;

    $chain = new MappingDriverChain();
    $chain->addDriver($entityDriver, 'App\\Entity\\');
    $chain->addDriver($entityFooDriver, 'App\\EntityFoo\\');

With these prefixes, ``App\Entity\User`` and ``App\Entity\Nested\User`` go to
``$entityDriver``, while ``App\EntityFoo\User`` goes to ``$entityFooDriver``.

Reflection
==========

Doctrine uses reflection to set and get the data inside your objects. The
``Doctrine\Persistence\Mapping\ReflectionService`` is the primary interface needed for a Doctrine mapper.

.. code-block:: php

    namespace Doctrine\Persistence\Mapping;

    interface ReflectionService
    {
        public function getParentClasses($class);
        public function getClassShortName($class);
        public function getClassNamespace($class);
        public function getClass($class);
        public function getAccessibleProperty($class, $property);
        public function hasPublicMethod($class, $method);
    }

Doctrine provides an implementation of this interface in the class named
``Doctrine\Persistence\Mapping\RuntimeReflectionService``.

Implementations
===============

There are several different implementations of the Doctrine Persistence APIs.

- ORM_ - The Doctrine Object Relational Mapper is a data mapper for relational databases.
- `MongoDB ODM`_ - The Doctrine MongoDB ODM is a data mapper for MongoDB.
- `PHPCR ODM`_ - The Doctrine PHPCR ODM a data mapper built on top of the PHPCR API.

.. _ORM: https://www.doctrine-project.org/projects/orm.html
.. _MongoDB ODM: https://www.doctrine-project.org/projects/mongodb-odm.html
.. _PHPCR ODM: https://www.doctrine-project.org/projects/phpcr-odm.html
.. _Doctrine Common: https://www.doctrine-project.org/projects/common.html
