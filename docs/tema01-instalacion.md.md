# Tema XX: [Título del tema]

| | |
|---|---|
| **Fecha de inicio** | dd/mm/aaaa |
| **Fecha de fin** | dd/mm/aaaa |
| **Tiempo dedicado** | X horas |
| **Rama de Git** | `temaXX` |

---

## 1. 🎯 Objetivo del tema

<!-- Instalacion del proyecto con Docker y creación del proyecto Laravelml -->

---

## 2. 🛠️ Desarrollo paso a paso

<!-- Un apartado por cada paso importante. Para cada uno:
     - Qué haces y POR QUÉ.
     - El comando o el código, en un bloque de código (nunca como captura).
     - Una captura solo si aporta algo visual (navegador, resultado, estructura...). -->

### 2.1 Creación de vistas

Se van a crear tres vistas llamadas: home about y contact

Vista "about.blade.php"

![Descripcion dela captura] (img)

Vista "contact.blade.php"

![Descripción de la captura](img/temaXX/01-descripcion.png)

Vista "home.blade.php"

### 2.2 Definicion de rutas

Se modifica el fichero *route/web.php* de la siguiente forma:
``` php
     Route::view('/', 'landing.index')-> name('index');
     Route::view('/about', 'landing.about')     ->     name('about');

---

## 3. 📋 Resumen de comandos utilizados

| Comando | Para qué sirve |
|---------|----------------|
| `composer ...` | ... |
| `docker` | ... |

---

## 4. 🐞 Problemas encontrados y soluciones

<!-- Documenta TODOS los problemas, aunque te parezcan tontos.
     Copia el error como texto, no como captura.
     Si no has tenido ningún problema, documenta al menos algo que hayas tenido que investigar. -->

### Problema 1: Comprobacion del funcionamiento de lavarevl despues de su instalacion

**Qué estaba haciendo:** Comprobar el correcto funcionamiento de Laravel una vez creado el proyecto basico

**Error:**

```
Acceso denegado
```

**Causa:** Posible problema de permisos.

**Solución:**

Ejectuamos en una terminal los siguientes comandos
```bash
docker exec -it proyecto-php-1 bash
	php artisan key:generate
	chmod -R 775 storage bootstrap/cache
	chown -R www-data:www-data storage bootstrap/cache
```
Posteriormente sera necesario añadir en el fichero .env los siguientes comandos:
``` bash
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=test
DB_USERNAME=alumno
DB_PASSWORD=alumno
SESSION_DRIVER=file
```
**Fuente:** Chatgpt


## 5. ✅ Resultado final

Se van a crear tres vistas llamadas: home about y contact

Vista "about.blade.php"
![Descripción de la captura](img/temaXX/01-descripcion.png)

Vista "contact.blade.php"
![Descripción de la captura](img/temaXX/01-descripcion.png)

Vista "home.blade.php"
![Descripción de la captura](img/temaXX/01-descripcion.png)
---

## 6. 💭 Conclusiones

- **Qué he aprendido:** ...
- **Qué me ha costado más:** ...
- **Qué haría diferente / dudas pendientes:** ...
