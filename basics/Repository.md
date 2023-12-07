Repository classes mediate between the application's domain/business logic and
the data access logic, typically a database.  
They handle all interactions with the data source, such as a database,
file system, or other external services.    
The primary purpose of a repository is to encapsulate the logic required to access
the data and provide a simplified interface to the rest of the application.

### Naming

Just like every component of this project, repositories should follow the
[Single Responsibility Principle](https://github.com/samuelgfeller/slim-example-project/wiki/Single-Responsibility-Principle-(SRP)).  
For every service class that needs access to an external data source, a repository
has to exist.

The repository should be named after the service class that uses it with the suffix "Repository"
to differentiate it.

For example, if the `ClientCreator` service wants to insert a client into the database, a
`ClientCreatorRepository` has to exist.

### Content

Every public method of a repository contains a data access query that is prepared and executed.

The result is returned as single value, as a
[DTO](https://github.com/samuelgfeller/slim-example-project/wiki/Domain#data-transfer-object-dto)
or an array.

Business logic should be kept outside the repository.

## Database access with the CakePHP Query Builder

For security reasons, a query builder is used in this project for database access.

CakePHP's `cakephp/database` library offers an efficient query builder with user-friendly interfaces.

The documentation can be found [here](https://book.cakephp.org/5/en/orm/query-builder.html). 
Below is a head-start.

The repositories work with the `QueryFactory` utility class, 
that offers an additional abstraction layer to the query builder library.
It manages the connection and provides the default CRUD query instances and some custom ones for 
insertion and deletion.

### Basic operations with the Query Builder

#### Select query

```php
$query = $this->queryFactory->selectQuery();
$results = $query->select(['field1', 'field2'])->from('table')->execute()->fetchAll('assoc');
```

#### Join query

```php
$results = $query->select(['field1', 'field2'])->from('table')->join(
        ['table2' => 'table2.id = table.foreign_key']
    )->execute()->fetchAll('assoc');
```
#### More complex join query
```php
$results = $query->select(['field1', 'field2'])->from('table')->join(
        't2' => ['table' => 'table2', 'type' => 'LEFT', 'conditions' => 't2.id = table.foreign_key'],
        't3' => ['table' => 'table3', 'type' => 'LEFT', 'conditions' => 't3.id = t2.foreign_key',],
    )->execute()->fetchAll('assoc');
```

#### Update query

```php
$query = $this->queryFactory->updateQuery();
return $query->update('table')->set(['field' => 'new_value'])->where(['id' => $id])->execute()->rowCount();
```

#### Insert query

1. Insert a single row of data
   ```php
   $insertQuery = $this->queryFactory->insertQueryWithData(['field1' => 'value1', 'field2' => 'value2']);
   return $insertQuery->into('table')->execute()->lastInsertId();
   ```

2. Insert multiple rows of data
   ```php
   $data = [
        ['field1' => 'value1', 'field2' => 'value2'],
        ['field1' => 'value3', 'field2' => 'value4'],
   ];
   $insertQuery = $this->queryFactory->insertQueryMultipleRows($data);
   return $insertQuery->into('table')->execute()->lastInsertId();
   ```

3. Insert a row of data with custom columns
   ```php
   $query = $this->queryFactory->insertQuery();
   return $query->insert(['field1', 'field2'])->values(['value1', 'value2'])->into('table')->execute()->lastInsertId();
   ```

#### Delete query
The `QueryFactory` class provides two methods to delete records from a database:   

1. Soft delete  
   `softDeleteQuery` sets the `deleted_at` column to the actual datetime 
   ```php
   $query = $this->queryFactory->softDeleteQuery('user')->where(['id' => 1]);
   return $query->execute()->rowCount() > 0;
   ```
2. Hard delete
   `hardDeleteQuery` actually deletes the record from the database forever
   ```php
   $query = $this->queryFactory->hardDeleteQuery()->delete('user')->where(['id' => 1]);
   return $query->execute()->rowCount() > 0;
   ```