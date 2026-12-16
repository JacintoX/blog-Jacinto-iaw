---
layout: post
title: "Códigos de estado HTTP: qué significan y quién los envía"
subtitle: "Bloque 2 · APIs, códigos HTTP y herramientas — Alumno B"
date: 2026-12-16 10:00:00 +0100
categories: [apis, http]
tags: [http, códigos-de-estado, apis, rest]
author: "[Tu nombre]"
---

*Bloque 2 · APIs, códigos HTTP y herramientas — Alumno B*

## Introducción al tema

Cada vez que una aplicación habla con una API, el servidor contesta con un **código de estado**: un número de tres cifras que resume cómo ha ido la petición. Un `200` dice «todo bien»; un `404`, «eso no existe»; un `500`, «se me ha roto algo». Saber leer estos números es lo primero que hacemos cuando algo falla: nos dice si el problema está en nuestra petición, en el servidor o en algún punto intermedio.

Este artículo forma parte de una serie de tres. Mi compañero/a [Nombre del Alumno A] explica en [«Título del artículo A»](URL_ARTICULO_A) cómo funciona una API REST: las peticiones, los métodos (`GET`, `POST`, `PUT`, `DELETE`) y las respuestas. Aquí nos centramos en una parte concreta de esas respuestas: el código de estado. Más adelante, [Nombre del Alumno C] muestra en [«Título del artículo C»](URL_ARTICULO_C) las herramientas con las que se ven y se prueban estos códigos.

## Desarrollo

### 1. Qué es un código de estado y dónde aparece

El código va en la primera línea de cada respuesta HTTP, junto a la versión del protocolo y una frase corta para humanos:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"error": "Usuario no encontrado"}
```

La **primera cifra** indica la familia (4 = error del cliente) y las **otras dos**, el caso concreto (04 = no existe). Los programas leen el número; la frase es solo orientativa, y en HTTP/2 y HTTP/3 ni siquiera se envía.

Dónde se ve:

- **Navegador:** DevTools › pestaña *Red* › columna *Status*.
- **Herramientas:** Postman, Insomnia o `curl -i`.
- **Código:** `response.status` en JavaScript.
- **Servidores:** los logs de la API y del proxy.

### 2. Las cinco familias

![Infografía: las cinco familias de códigos de estado HTTP]({{ '/assets/img/http-status/familias-http.svg' | relative_url }})

| Familia | Significado | Qué hacer |
| --- | --- | --- |
| **1xx** Información | Respuesta provisional: la petición sigue en curso. | Nada; casi nunca se ve. |
| **2xx** Éxito | La petición se recibió, se entendió y se aceptó. | Usar la respuesta. |
| **3xx** Redirección | Falta un paso, normalmente ir a otra URL. | Seguir la cabecera `Location`. |
| **4xx** Error del cliente | La petición tiene un fallo. | Corregirla; repetirla igual no sirve. |
| **5xx** Error del servidor | La petición era válida, pero el servidor falló. | Reintentar más tarde puede servir. |

Si un cliente recibe un código que no conoce, por ejemplo `299`, lo trata como el `x00` de su familia: en este caso, como un `200`.

### 3. Códigos de éxito: 200, 201 y 204

| Código | Cuándo se usa | Ejemplo |
| --- | --- | --- |
| `200 OK` | Éxito genérico; la respuesta trae contenido. | `GET /productos` devuelve la lista |
| `201 Created` | Se ha creado un recurso. Suele llevar la cabecera `Location` con su URL. | `POST /usuarios` → `Location: /usuarios/8` |
| `204 No Content` | Éxito sin cuerpo que devolver. | `DELETE /usuarios/8` → respuesta vacía |

### 4. Redirecciones y errores del cliente

| Código | Qué indica | Ejemplo |
| --- | --- | --- |
| `301 Moved Permanently` | El recurso se ha movido para siempre a la URL de `Location`. | Una web cambia de dominio |
| `302 Found` | El recurso está temporalmente en otra URL. | Redirigir al login y volver |
| `400 Bad Request` | La petición está mal formada y el servidor no la entiende. | JSON sin cerrar |
| `401 Unauthorized` | No estás autenticado: falta el token o no es válido. | Token caducado |
| `403 Forbidden` | Estás autenticado, pero no tienes permiso. | Un alumno intenta borrar notas |
| `404 Not Found` | No existe nada en esa URL. | `GET /usuarios/999` |
| `429 Too Many Requests` | Demasiadas peticiones en poco tiempo. Suele llevar `Retry-After`. | Pasar de 100 peticiones por minuto |

Aunque se llame «Unauthorized», `401` significa **no autenticado**: va de identidad, no de permisos.

### 5. Errores del servidor

| Código | Qué indica | Quién lo suele enviar |
| --- | --- | --- |
| `500 Internal Server Error` | Fallo inesperado en el código, como una excepción que nadie capturó. | La API |
| `502 Bad Gateway` | Un intermediario no pudo conectar con el servidor de detrás o recibió una respuesta inválida. | Proxy o API gateway |
| `503 Service Unavailable` | El servicio no puede atender ahora (sobrecarga o mantenimiento). Es temporal. | La API o el balanceador |
| `504 Gateway Timeout` | Un intermediario conectó, pero el servidor de detrás no respondió a tiempo. | Proxy o API gateway |

### 6. Las parejas que más confunden

| Pareja | Diferencia | La pregunta que lo decide |
| --- | --- | --- |
| `400` / `422` | `400`: no se entiende la petición (JSON roto). `422`: se entiende, pero los datos no son válidos (fecha de fin anterior a la de inicio). | ¿El servidor entiende la forma de la petición? |
| `401` / `403` | `401`: no sabemos quién eres; autentícate y repite. `403`: sabemos quién eres, pero no tienes permiso. | ¿Estás identificado? |
| `502` / `504` | `502`: el proxy no pudo hablar con la API. `504`: la API no contestó dentro del tiempo límite. | ¿La API contestó algo? |

La frontera entre `400` y `422` la decide cada API; lo importante es aplicarla siempre igual y documentarla.

### 7. ¿Y los códigos 6xx?

En HTTP **no existe una familia 6xx**. El estándar ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-status-codes)) solo define códigos entre `100` y `599`. Un código fuera de ese rango es inválido, y el cliente debería tratarlo como un `5xx`. Si te encuentras uno, suele ser:

- **Una extensión propia de un producto:** LinkedIn, por ejemplo, responde `999` a los bots.
- **Un código interno de una librería o herramienta**, que no viene del servidor.
- **Un error de otro nivel:** en el navegador, `status 0` significa que no llegó ninguna respuesta HTTP (fallo de red, de DNS o de CORS).
- **Otro protocolo:** SIP, el de la telefonía por internet, sí tiene códigos 6xx.

Conviene ceñirse al estándar porque navegadores, proxies, cachés y herramientas de monitorización solo entienden `100–599`. Lo correcto es usar el código estándar más cercano y explicar el detalle en el cuerpo de la respuesta.

## Ejemplo práctico: ¿quién responde?

Para elegir el código correcto hay que pensar **en qué punto del camino se detecta el problema**. Entre el cliente y la API suele haber un intermediario (un reverse proxy como Nginx, un balanceador o un API gateway), y ese intermediario responde por su cuenta en algunos casos.

![Diagrama: camino de una petición y códigos que genera cada componente]({{ '/assets/img/http-status/quien-responde.svg' | relative_url }})

Tres situaciones para practicar:

**1. La app de la cafetería.** Una app hace 150 peticiones en un minuto a `/pedidos`, y el API gateway permite 100 por minuto y usuario.
→ **`429 Too Many Requests`, enviado por el API gateway.** La petición ni llega a la API. Debería incluir `Retry-After` para que la app espere antes de reintentar. No es `503`, porque el servicio funciona para todos; el problema es el ritmo de este cliente.

**2. Borrar una nota.** Lucía, con un token válido de alumna, envía `DELETE /notas/42`, pero solo los profesores pueden borrar notas.
→ **`403 Forbidden`, enviado por la API.** Su lógica de permisos comprueba el rol. No es `401`, porque el token es válido y se sabe quién es Lucía.

**3. La consulta que nunca termina.** Nginx espera como máximo 30 segundos y la API se queda bloqueada en una consulta lentísima a la base de datos.
→ **`504 Gateway Timeout`, enviado por el reverse proxy.** Si la API estuviera caída y Nginx no pudiera ni conectar, sería `502`. Si la API detectara el fallo y respondiera ella, sería `500` o `503`.

Puedes comprobarlo tú mismo con `curl -i`, que muestra la línea de estado de la respuesta:

```bash
curl -i https://httpbin.org/status/404
# HTTP/2 404
```

## Vídeo

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/3o6SXPA4xZY" title="Códigos de Estado HTTP (Render2Web)" frameborder="0" allowfullscreen></iframe>

**[Códigos de Estado HTTP](https://www.youtube.com/watch?v=3o6SXPA4xZY)**, del canal Render2Web · Duración: 3:53 · En español.

Qué aporta: forma parte de un curso de creación de APIs REST, así que presenta los códigos de estado desde el punto de vista de quien programa la API y tiene que elegir qué código devolver. Refuerza el punto clave de este artículo: cada respuesta debe llevar el código que describe lo que ha pasado de verdad.

## Resumen

| Familia | En una frase |
| --- | --- |
| 1xx | Espera, la petición sigue en curso. |
| 2xx | Ha funcionado. |
| 3xx | Lo que buscas está en otra parte. |
| 4xx | Corrige tu petición: el fallo es del cliente. |
| 5xx | Ha fallado el servidor o un intermediario. |

## Referencias y artículos del equipo

**Artículos del equipo**

- [«Título del artículo A»](URL_ARTICULO_A), de [Nombre del Alumno A]: qué es una API REST y cómo se construyen las peticiones. Es la base de este artículo: cada petición que describe acaba en uno de estos códigos.
- [«Título del artículo C»](URL_ARTICULO_C), de [Nombre del Alumno C]: herramientas para probar APIs. Con ellas se ven en la práctica los códigos explicados aquí.

**Documentación técnica**

- [RFC 9110, HTTP Semantics: Status Codes](https://www.rfc-editor.org/rfc/rfc9110#name-status-codes) — el estándar oficial.
- [RFC 6585, sección 4: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585#section-4)
- [MDN Web Docs: códigos de estado de respuesta HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Status)

**Artículos de divulgación**

- [Kinsta: lista de códigos de estado HTTP](https://kinsta.com/es/blog/codigos-de-estado-de-http/)
- [SEOptimer: diferencia entre los errores 401 y 403](https://www.seoptimer.com/es/blog/401-vs-403-error/)
- [Hyperping: 401 vs 403, cuándo usar cada uno en una API](https://hyperping.com/blog/401-vs-403-status-codes-whats-the-difference) (en inglés)
