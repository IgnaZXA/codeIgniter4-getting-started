# CodeIgniter 4 Application Starter

## What is CodeIgniter?

CodeIgniter is a PHP full-stack web framework that is light, fast, flexible and secure.
More information can be found at the [official site](https://codeigniter.com).

This repository holds a composer-installable app starter.
It has been built from the
[development repository](https://github.com/codeigniter4/CodeIgniter4).

More information about the plans for version 4 can be found in [CodeIgniter 4](https://forum.codeigniter.com/forumdisplay.php?fid=28) on the forums.

You can read the [user guide](https://codeigniter.com/user_guide/)
corresponding to the latest version of the framework.

## Installation & updates

`composer create-project codeigniter4/appstarter` then `composer update` whenever
there is a new release of the framework.

When updating, check the release notes to see if there are any changes you might need to apply
to your `app` folder. The affected files can be copied or merged from
`vendor/codeigniter4/framework/app`.

## Setup

Copy `env` to `.env` and tailor for your app, specifically the baseURL
and any database settings.

## Important Change with index.php

`index.php` is no longer in the root of the project! It has been moved inside the *public* folder,
for better security and separation of components.

This means that you should configure your web server to "point" to your project's *public* folder, and
not to the project root. A better practice would be to configure a virtual host to point there. A poor practice would be to point your web server to the project root and expect to enter *public/...*, as the rest of your logic and the
framework are exposed.

**Please** read the user guide for a better explanation of how CI4 works!

## Repository Management

We use GitHub issues, in our main repository, to track **BUGS** and to track approved **DEVELOPMENT** work packages.
We use our [forum](http://forum.codeigniter.com) to provide SUPPORT and to discuss
FEATURE REQUESTS.

This repository is a "distribution" one, built by our release preparation script.
Problems with it can be raised on our forum, or as issues in the main repository.

## Server Requirements

PHP version 8.2 or higher is required, with the following extensions installed:

- [intl](http://php.net/manual/en/intl.requirements.php)
- [mbstring](http://php.net/manual/en/mbstring.installation.php)

> [!WARNING]
> - The end of life date for PHP 7.4 was November 28, 2022.
> - The end of life date for PHP 8.0 was November 26, 2023.
> - The end of life date for PHP 8.1 was December 31, 2025.
> - If you are still using below PHP 8.2, you should upgrade immediately.
> - The end of life date for PHP 8.2 will be December 31, 2026.

Additionally, make sure that the following extensions are enabled in your PHP:

- json (enabled by default - don't turn it off)
- [mysqlnd](http://php.net/manual/en/mysqlnd.install.php) if you plan to use MySQL
- [libcurl](http://php.net/manual/en/curl.requirements.php) if you plan to use the HTTP\CURLRequest library

## Codeigniter installation process
TODO

## Setting up steps
... una vez instalado el proyecto...
Siguiendo los pasos desde --> [first app --> static pages](https://codeigniter.com/user_guide/guides/first-app/static_pages.html)

#### Crear rutas
- Se crean en el archivo ***app/Config/Routes.php***
- Una ruta asocia una URI a un método del controlador (en codeigniter4 --> un controlador es una clase que extiende a BaseController). Por ejemplo:

```php
$routes->get('/', 'Home::index'); // Asocia la ruta raiz del dominio con el método *index()* del controlador llamado **Home**, utilizando la operación *get*.
$routes->get('pages', [Pages::class, 'index']); // Parecido a la primera ruta descrita pero escrito de otra manera
$routes->get('(:segment)', [Pages::class, 'view']); //
```

Las rutas resultantes serían: 
http://localhost:8080/
http://localhost:8080/pages
http://localhost:8080/cualquier-cosa-menos-pages  --> (al aparecer primero pages se dirigiría primero a pages que a la ruta :segment)

 Para saber más sobre el enrutado de CodeIgniter4 pulsa [aquí](https://codeigniter.com/user_guide/incoming/routing.html).
 
#### Crear controladores
- Un controlador sirve para gestionar las páginas estáticas. No es más que una clase que ayuda a delegar trabajo, es el pegamento de de tu aplicación web. 

- Los controladores se almacenan en la carpeta: ***app/Controllers***, en ese directorio es donde se definen los controladores.

- Siempre debes tener cuidado con las mayúsculas y minúsculas en los nombres de archivo. Muchos desarrolladores trabajan en sistemas de archivos que no distinguen entre mayúsculas y minúsculas en Windows o macOS. Sin embargo, la mayoría de los entornos de servidor utilizan sistemas de archivos que sí distinguen entre mayúsculas y minúsculas. Si el uso de mayúsculas en el nombre del archivo es incorrecto, el código que funciona en local no funcionará en el servidor.

- Vamos a analizar este controlador: 


```php
<?php

namespace App\Controllers;

class Pages extends BaseController
{
    public function index()
    {
        return view('welcome_message');
    }

    public function view(string $page = 'home')
    {
        // ... 
    }
}
```

1. El view en index es el view que codeiginiter declara globalmente, es decir, que no pertenece a ninguna clase ni namespace `(se define algo global fuera de clases o en un archivo que no usa la instrucción namespaces)`, pero el controlador Pages declara uno propio.

2. El método view() declarado en el controlador sirve para mostrar una página web. Se puede apreciar que también en el controlador Home y se usa para mostrar la página de bienvenida de CodeIgniter, como en Pages.

- El controlador es lo que se convertirá en el **centro de cada solicitud** a tu aplicación web. Como cualquier clase de PHP, lo referencias dentro de tus controladores usando $this.

#### Crear Vistas

- Las vistas se almacenan dentro de la carpeta: ***app/Views***, 
- Los componentes y las platillas se guardan en ***app/Views/templates***
- Los cuerpos de las páginas estáticas se guardan en: ***app/Views/pages***

... una vez creados los archivos home.php y about.php ... 

