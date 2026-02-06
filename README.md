# GFS Manager

## Description

This is a [Laravel](https://laravel.com) project that provides a robust framework for web application development. 
Laravel offers an elegant syntax, making the development process easy and enjoyable.

## Prerequisites

Before setting up the project, make sure you have the following installed on your machine:

### Dependencies

- **PHP version**: `^8.1`
- **Laravel version**: `^10.10`
- **Docker version**: `27.2.0` 
- **Docker Compose**: `2.29.2`

  ```bash
  php -v
  ```

### Node.js

- **Node version**: `>= 14.x`
  The project requires Node.js for front-end asset management (via Laravel Mix). Make sure you have Node installed:

  ```bash
  node -v
  ```

### Composer

- **Composer version**: `>= 2.0`

  Laravel relies on Composer to manage dependencies. Ensure that Composer is installed and up-to-date:

  ```bash
  composer -V
  ```

## Installation

Once you have all the prerequisites installed, follow these steps to set up the project locally:

### 1. Clone the repository

```bash
git clone https://github.com/12leandry/erphr.git as erphr
cd gfs-manager
```

### 2. Create necessary directories

This project requires specific cache and view directories to avoid errors during the installation process. 
To prevent the error: `"Please provide a valid cache path."`, you must create these directories manually.

- Create the `cache` directory inside `bootstrap`:

  ```bash
  mkdir -p bootstrap/cache
  ```

- Create the `framework/views` and `framework/sessions` directory inside `storage`:

  ```bash
  mkdir storage/framework/{sessions,views,cache}
  ```

### 3. Install dependencies

Next, install the PHP dependencies using Composer:

```bash
composer install
```

> **Note:** It's important to run `composer install` rather than `composer update`, as `composer install` uses the `composer.lock` file to ensure all dependencies match the exact versions specified in the lock file, ensuring consistency across environments.

### 4. Set file permissions

Ensure the web server can write to the necessary directories:

```bash
chmod -R 775 storage bootstrap/cache
```

### 5. Set up environment variables

Copy the `.env.example` file to create your `.env` configuration:

```bash
cp .env.example .env
```

Then, generate the application key:

```bash
php artisan key:generate
```

### Run MySQL with Docker

Before migrating all the database schema, if you want to use a MySQL Docker image for the application,
just run the command at the root level of the project :

```bash
docker compose up -d

```

Now you can migrate the schema with : `php artisan migrate`

### 6. Install Node.js dependencies

To manage the frontend assets, run the following commands to install Node dependencies:

```bash
npm install
```

### 7. Run the development server

Once the installation is complete, you can serve the application locally using Laravel's built-in development server:

```bash
php artisan serve
```

### Optional: Compile Assets

If you're working on the frontend, you may need to compile the assets using Laravel Mix:

```bash
npm run dev
```

For production:

```bash
npm run prod
```

## Troubleshooting

If you encounter the error `"Please provide a valid cache path."` during `composer install`, make sure the directories `bootstrap/cache` and `storage/framework/views` have been created and have the appropriate permissions.

## Contributing

If you'd like to contribute to this project, please open an issue or submit a pull request.

## License

VTC All Rights Reserved.

