# PHP CRUD App

Create, read, update and delete users and posts in plain PHP. Each post belongs to a user and can have several images, linked through a foreign key.

## Tech stack

PHP with PDO prepared statements, MySQL, HTML and CSS

## Setup

1. Clone the repository into your PHP server's web root:

   ```bash
   git clone https://github.com/Harshit2539/PHP_CRUD_App.git
   cd PHP_CRUD_App
   mkdir uploads
   ```

2. Create a MySQL database with `users`, `posts` and `post_images` tables. The repository does not include a schema file. The queries use `posts.user_id`, `posts.title`, `posts.content`, `post_images.post_id` and `post_images.image_path`.
3. Set your connection details in `db.php`.
4. Run `php -S localhost:8000` and open http://localhost:8000.

## Before using it in production

This is a learning project. It has no sign-in, and uploads are not checked for file type or size.
