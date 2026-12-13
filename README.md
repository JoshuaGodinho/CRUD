# ListLite

**PHP + MySQL To-Do App (CRUD)**

A simple to-do list web app that shows the four core database operations: create, read, update and delete.

## Business problem
Almost every business app, from inventory to CRM, is built on top of the same create, read, update and delete operations. Getting these basics right is the foundation for any data-driven tool.

## The problem
Let a user add tasks, see them in a list, edit them and remove them, with the data saved in a relational database so it isn't lost between visits.

## The solution
- **Back end:** PHP scripts for each operation (`add.php`, `update.php`, `delete.php`) and a shared MySQL connection (`db.php`).
- **Front end:** a Bootstrap page (`index.php`) that lists tasks in a table, with a modal form to add new ones.
- **Database:** a MySQL `crud` database with a `tasks` table.

## Impact
- A clean, minimal reference for the CRUD pattern that underpins most web applications.
- Easy to extend into a real tool, for example by adding users, due dates or categories.

## Tech stack
PHP, MySQL, Bootstrap 3, jQuery

## How to run
1. Install a local PHP + MySQL stack (for example XAMPP or MAMP).
2. Create a database named `crud` with a `tasks` table (`id` INT auto-increment primary key, `name` VARCHAR).
3. Update the connection details in `db.php` if yours differ from `localhost` / `root`.
4. Put the folder in your web root and open `http://localhost/CRUD/`.
