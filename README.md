# chessbase_front

Aplicación web en Angular 15 (febrero a junio de 2023, ciclo de DAM) para gestionar ejercicios de ajedrez. Su servidor es [chessbase_back](https://github.com/IkerAbad/chessbase_back).

## Qué hay

- Registro e inicio de sesión contra el servidor, con el token JWT guardado en el navegador y un interceptor que lo añade a las peticiones.
- Módulo de ejercicios (título, creador y número de jugadores): listado con paginación, «mis ejercicios» (protegido con un guard), vista, alta y edición.
- Páginas de perfil y tableros de usuario, moderador y administrador.
- Corregí el interceptor: la cabecera `Authorization` se enviaba con el nombre literal de la constante en lugar de su valor.
- `ng build` compila sin errores. No la he probado contra el servidor desde aquí.

## Cómo probarla

Hace falta el servidor en `http://localhost:8080` (la dirección está escrita en los servicios). Luego:

```
npm ci
npx ng serve
```

y abre `http://localhost:4200/`.

## Licencia

MIT, ver [LICENSE](LICENSE).

---

# chessbase_front (English)

A web application in Angular 15 (February to June 2023, DAM vocational course) to manage chess exercises. Its server is [chessbase_back](https://github.com/IkerAbad/chessbase_back).

## What's inside

- Sign-up and login against the server, with the JWT kept in the browser and an interceptor that adds it to requests.
- An exercises module (title, creator and number of players): a paginated list, "my exercises" (behind a guard), view, create and edit.
- Profile pages and user, moderator and admin boards.
- I fixed the interceptor: the `Authorization` header was being sent under the constant's literal name instead of its value.
- `ng build` compiles without errors. I have not tested it against the server from here.

## Trying it

You need the server at `http://localhost:8080` (the address is hardcoded in the services). Then:

```
npm ci
npx ng serve
```

and open `http://localhost:4200/`.

## License

MIT, see [LICENSE](LICENSE).
