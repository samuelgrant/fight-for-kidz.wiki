# Database Seeding

Within `database/seeds` there are several classes that can be used to seed sample data into the database, for use when testing the site. Unlike unit tests which use a temporary database held in memory, these classes will insert data into the database defined in the .env file.

## Initial Requirements
After creating or pulling new seeder classes, the command `composer dump-autoload` needs to be executed before seeder will work correctly. Failure to do this will result in a ReflectionException being thrown. 

## Seeding the Database
Running the command `php artisan db:seed` will call the run() function within DatabaseSeeder, which in turn will call the run() function in all other seeders. You can also command artisan to seed the database after a migration, for example `php artisan migrate:refresh --seed` will firstly roll back all migrations, then migrate all migrations, then run the database seeder.

To run a specific seeder, run the command `php artisan db:seed --class=ExampleSeederName`. This will call the run() function of the seeder class that you have specified.

## UsersTableSeeder
This seeder creates two user accounts having the following credentials:
<table>
 <tr>
  <th>Name</th>
  <th>Email</th>
  <th>Password</th>
  <th>Active</th>
 </tr>
 <tr>
  <td>Admin</td>
  <td>admin@example.com</td>
  <td>123456</td>
  <td>Yes</td>
 </tr>
 <tr>
  <td>Tester</td>
  <td>tester@example.com</td>
  <td>123456</td>
  <td>No</td>
 </tr>
</table>

You may use these accounts when testing basic functions of the site.

## Potential Errors
Before seeding the database, all id auto increments need to be reset. You cannot simply delete all records in a table and then re-seed. This is because certain foreign key references are hard-coded into the seeder. In other words, run migrate:refresh --seed to drop tables and thus reset auto increments before seeding.

