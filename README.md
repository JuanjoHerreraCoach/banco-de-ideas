# Banco de ideas

App personal para guardar ideas de contenido (YouTube e Instagram, canal personal y coach).
Funciona en el celular y en el PC, se instala como app y sincroniza entre dispositivos.

## Publicar en GitHub Pages

1. En github.com, con la cuenta que quieras usar, crea un repositorio **público** llamado `banco-de-ideas`.
2. Dentro del repositorio pulsa **Add file → Upload files** y arrastra todos los archivos de esta carpeta
   (`index.html`, `sw.js`, `manifest.webmanifest`, los cuatro `.png` y este README). Pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
4. Espera uno o dos minutos. Tu app quedará en `https://TU-USUARIO.github.io/banco-de-ideas/`.

## Primer uso

1. Abre ese link y pulsa **Crear mi cuenta** con tu correo y una contraseña (solo se puede crear una cuenta; después usa **Entrar**).
2. **Celular Android (Chrome):** menú ⋮ → *Instalar app*. Al mantener presionado el icono salen los accesos directos
   para crear una idea de YouTube/Instagram, personal/coach.
3. **iPhone (Safari):** botón Compartir → *Añadir a pantalla de inicio*. (iPhone no muestra los accesos directos del icono.)
4. **PC (Chrome o Edge):** icono de instalar en la barra de direcciones.

## Secciones

- **Contenido**: ideas de YouTube e Instagram para los canales Personal, Coach y Erre Complete.
- **★ Prioridad**: tu lista ordenada. Añade una idea con la estrella ★ o deslizándola a la derecha en el celular.
  Reordena arrastrando el icono ⠿ (o con las flechas ↑ ↓ del teclado). Desliza a la izquierda para quitarla.
- **Otros**: notas e ideas que no son de contenido, con casilla de "hecha".

## Atajos de teclado (PC)

| Tecla | Acción |
|---|---|
| `N` | Nueva idea |
| `1` `2` `3` `4` | Nueva idea Personal·YouTube / Coach·YouTube / Personal·Instagram / Coach·Instagram |
| `5` `6` | Nueva idea Erre Complete·YouTube / Erre Complete·Instagram |
| `C` `P` `O` | Ir a Contenido / Prioridad / Otros |
| `/` | Buscar |
| `B` | Lista o tablero |
| `Ctrl` + `S` | Guardar ahora (en el editor) |
| `Esc` | Cerrar |
| `?` | Ver ayuda |

## Actualizar la app

Cambia el archivo en GitHub (lápiz de editar o subir de nuevo). En uno o dos minutos se actualiza.
Si el celular sigue mostrando la versión anterior, ciérrala del todo y ábrela otra vez.

## Datos

Las ideas viven en un proyecto de Supabase llamado *Banco de ideas*, con acceso solo para tu cuenta.
La clave que aparece en `index.html` es pública por diseño: sin tu sesión no da acceso a ninguna idea.
