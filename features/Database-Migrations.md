As the application evolves over time, database tables are created, dropped and changed. 
 
On the machine of other developers, in the testing environment and in the production environment, 
it wouldn't be practical to constantly manually apply all these changes to the database.

Database migrations are essentially a version control for databases, a way to keep track of the 
changes and apply them to the database of other environments. 

Every set of changes is stored in a "migration" PHP file.

This project uses the [phinx](https://phinx.org/) migration library which is framework-independent, 
straightforward, uses pure PHP and SQL and has a great 
[documentation](https://book.cakephp.org/phinx/0/en/index.html).

The migrations have to be created manually, and there is no command that automatically creates
them from a previous database schema or migration file.

For this reason, the library [`odan/phinx-migrations-generator`](https://github.com/odan/phinx-migrations-generator)
is added as a dev dependency. It can generate migration files by comparing the current database with 
the schema information from the `schema.php` file.

This is the only required dependency, it automatically installs phinx as well. 
```bash
composer require odan/phinx-migrations-generator --dev
```

## Configuration
The following directories have to exists for phinx to work:

* `resources/migrations` for the migration files
* `resources/schema` for the `schema.php` and `schema.sql` files
* `resources/seeds` for the database fillers with dummy data

### Phinx configuration
The configuration for phinx is in the file `config/defaults.php`:
```php
$settings['phinx'] = [
    'paths' => [
        'migrations' => $settings['root_dir'] . '/resources/migrations',
        'seeds' => $settings['root_dir'] . '/resources/seeds',
    ],
    'schema_file' => $settings['root_dir'] . '/resources/schema/schema.php',
    'default_migration_prefix' => 'db_change_',
    'generate_migration_name' => true,
    'environments' => [
        // Table that keeps track of the migrations
        'default_migration_table' => 'phinx_migrations_log',
        'default_environment' => 'local',
        'local' => [/* Environment specifics such as db credentials are added in env.phinx.php */],
    ],
];
```

### Environment configuration

The configuration file that is responsible for setting up the environment for Phinx 
to run migrations is `env.phinx.php`.  
It [instantiates the app](https://github.com/samuelgfeller/slim-example-project/wiki/Webserver-config-and-bootstrapping#bootstrapping),
which makes the [DI container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection)
available with all the necessary configuration.

Then it retrieves the PDO instance, gathers the `phinx` configurations and appends
the database name and the PDO connection to the `'local'` key before returning the phinx configuration array.

This file is invoked by the migration commands.

File: `config/env/env.phinx.php`
```php
use Cake\Core\Configure;
use Slim\App;

/** @var App $app */
$app = require __DIR__ . '/../bootstrap.php';

Configure::write('App.namespace', 'App');

$container = $app->getContainer();
$pdo = $container->get(PDO::class);
$config = $container->get('settings');
$database = $config['db']['database'];

$phinxConfig = $config['phinx'];

$phinxConfig['environments']['local'] = [
    // Set database name
    'name' => $database,
    'connection' => $pdo,
];

return $phinxConfig;
```

### SQL Schema generation
To perform integration tests that involve database tables, we need to be able to 
quickly set up the database in the `setUp` method. The fastest and most efficient
way is to have a `sql` schema file that can be imported into the database.  

This `schema.sql` is generated in the `SqlSchemaGenerator` and is called 
after the generation of a new migration file by the command line.

It requires 2 parameters: the PDO connection instance and the root path of the project.


File: `src/Infrastructure/Console/SqlSchemaGenerator.php`
```php
<?php

namespace App\Infrastructure\Console;

use PDO;
use PDOStatement;
use UnexpectedValueException;

/**
 * Generates schema.sql with current database.
 */
readonly class SqlSchemaGenerator
{
    // Instantiated in DI container
    public function __construct(
        private PDO $pdo,
        private string $rootPath
    ) {
    }

    public function generateSqlSchema(): int
    {
        echo sprintf('Use database: %s', (string)$this->query('select database()')->fetchColumn());

        // Execute SQL query to get all table names from the current database
        $statement = $this->query('SELECT table_name FROM information_schema.tables WHERE table_schema = database()');

        $sql = [];
        // Loop through each table in the database
        while ($row = $statement->fetch(PDO::FETCH_ASSOC)) {
            // Changes the case of the keys in the fetched row to lower case
            $row = array_change_key_case($row);
            // Execute SQL query to get the 'CREATE TABLE' statement for the current table
            $statement2 = $this->query(sprintf('SHOW CREATE TABLE `%s`;', (string)$row['table_name']));
            // Fetch the 'CREATE TABLE' statement and remove the 'AUTO_INCREMENT' part
            $createTableSql = $statement2->fetch()['Create Table'];
            $sql[] = preg_replace('/AUTO_INCREMENT=\d+/', '', $createTableSql) . ';';
        }
        
        // Join all the 'CREATE TABLE' statements into a single string, separated by two newlines
        $sql = implode("\n\n", $sql);
    
        // Write the generated SQL statements to a file
        $filename = $this->rootPath . '/resources/schema/schema.sql';
        file_put_contents($filename, $sql);

        echo sprintf("\nGenerated file: %s", realpath($filename));
        
        // Return 0 to indicate that the method has completed successfully
        return 0;
    }

    private function query(string $sql): PDOStatement
    {
        $statement = $this->pdo->query($sql);

        if (!$statement) {
            throw new UnexpectedValueException('Query failed');
        }

        return $statement;
    }
}
```

### Migration commands
In order 

Partial file: `composer.json`
```json
{
  "scripts": {
    "schema:generate": [
      "php bin/console.php DatabaseSqlSchemaGenerator generateSqlSchema",
      "@add-migrations-to-git"
    ],
    "migration:create": "phinx create -c config/env/env.phinx.php --ansi",
    "migration:generate": [
      "phinx-migrations generate --overwrite -c config/env/env.phinx.php --ansi",
      "@schema:generate"
    ],
    "migrate": "phinx migrate -c config/env/env.phinx.php --ansi -vvv",
    "add-migrations-to-git": "git add resources/migrations/* && git add resources/schema/*"
  }
}
```



the changes (migrating), they are executed in the order they were created. 



