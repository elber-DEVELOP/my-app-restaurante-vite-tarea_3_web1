# Aplicación de Restaurantes

Aplicación web de una sola página para consultar restaurantes, buscar por sus datos, agregar nuevos registros y asignar una calificación de una a cinco estrellas. La interfaz está desarrollada con React y Vite. Los registros se cargan desde Cloud Firestore; también hay restaurantes de ejemplo y un respaldo limitado en `localStorage`.

## Funcionalidades

- Muestra tarjetas con nombre, descripción, dirección, imagen y calificación.
- Filtra la lista en el navegador por nombre, descripción, dirección o calificación.
- Permite registrar un restaurante con nombre, descripción, dirección, URL de imagen y calificación.
- Permite seleccionar una calificación de una a cinco estrellas.
- Muestra restaurantes de ejemplo cuando Firestore no contiene registros.
- Si Firestore rechaza una creación por falta de permisos, guarda ese restaurante localmente en el navegador.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| React 19 y React DOM | Componentes y renderizado de la interfaz. |
| Vite 6 | Servidor de desarrollo y compilación para producción. |
| React Router DOM 7 | Rutas del lado del cliente. |
| Firebase 11 / Cloud Firestore | Lectura, creación y actualización de restaurantes. |
| Bootstrap 5 | Estilos base y utilidades de diseño. |
| React Icons | Iconos de la interfaz. |
| ESLint 9 | Análisis estático de JavaScript y JSX. |
| `localStorage` | Respaldo local limitado para restaurantes creados cuando Firestore rechaza la escritura por permisos. |

`sweetalert2` está declarado como dependencia, pero no se utiliza en el flujo actual de la interfaz.

## Requisitos

- Node.js y npm.
- Conexión a Internet para instalar paquetes, cargar imágenes externas y comunicarse con Firebase.
- Un proyecto Firebase con Cloud Firestore habilitado para usar almacenamiento remoto.

## Instalación y ejecución

Desde la carpeta del proyecto, instala las dependencias usando el archivo de bloqueo:

```bash
npm ci
```

Inicia el servidor de desarrollo:

```bash
npm run dev
```

Abre en el navegador la dirección que Vite muestra en la terminal, normalmente `http://localhost:5173`. Para detener el servidor, presiona `Ctrl+C` en esa terminal.

En Windows, si PowerShell bloquea el script `npm.ps1`, usa `npm.cmd`:

```powershell
npm.cmd ci
npm.cmd run dev
```

## Configuración de Firebase

La inicialización de Firebase está en `src/firebase/firebaseConfig.js`. Ahí se configura la aplicación web de Firebase, se obtiene Firestore y se intenta inicializar Analytics si el navegador lo soporta. Analytics es opcional; un problema con Analytics no debería impedir el uso de Firestore.

Para utilizar otro proyecto:

1. Crea un proyecto en Firebase Console y registra una aplicación web.
2. Habilita Cloud Firestore y crea una base de datos.
3. Reemplaza el objeto `firebaseConfig` de `src/firebase/firebaseConfig.js` con la configuración de la aplicación web de ese proyecto.
4. Configura las reglas de Firestore para permitir las lecturas y escrituras que requiere la aplicación.

La colección utilizada por la interfaz activa se llama **`restaurants`**. La aplicación no implementa autenticación ni control de acceso por usuario. No publiques Firestore con reglas de lectura y escritura abiertas: para un despliegue público, configura autenticación y reglas acordes con los permisos requeridos.

La configuración web de Firebase se utiliza en el cliente y no equivale a una contraseña. La seguridad de los datos depende de las reglas de Firestore y de las restricciones configuradas para el proyecto.

## Uso y funcionamiento

### Carga de restaurantes

Al abrir la aplicación, `src/pages/home.jsx` consulta la colección `restaurants`. Si la consulta devuelve documentos, esos documentos forman la lista principal. Si la colección está vacía, se muestran cuatro restaurantes definidos como ejemplos en el código; estos ejemplos no se insertan automáticamente en Firestore.

Si la lectura de Firestore falla, la pantalla muestra los ejemplos y agrega los registros encontrados en el almacenamiento local `restaurantes_locales`, si los hay.

### Búsqueda

La opción **Buscar** navega a `/buscar` y activa el campo de búsqueda. El filtrado ocurre localmente, sin enviar una consulta nueva por cada letra, y considera nombre, descripción, dirección y calificación.

### Registro

El formulario de **Nuevo Restaurante** requiere los cinco campos: nombre, descripción, dirección, URL de imagen y calificación. La calificación es numérica y el control HTML establece un mínimo de 1 y máximo de 5.

Al guardar, la interfaz intenta crear un documento en Firestore con esos campos y `createdAt` (fecha y hora como texto ISO). Si Firestore responde `permission-denied`, guarda el registro en `localStorage` bajo la clave `restaurantes_locales`. Otros errores de escritura se muestran en la interfaz.

Los registros locales existen únicamente en ese navegador y perfil; no se sincronizan con Firebase, con otros navegadores ni con otros usuarios.

### Calificaciones

Al seleccionar estrellas, la interfaz actualiza visualmente la tarjeta e intenta guardar el nuevo valor en el campo `rating`. Los documentos de Firestore se actualizan por su identificador de documento; los registros locales se actualizan en `localStorage`.

La calificación es un único valor guardado en el restaurante, no una colección de votos por usuario ni un promedio. Los restaurantes de ejemplo tienen identificadores locales de muestra y no necesariamente corresponden a documentos de Firestore, por lo que guardar su calificación puede fallar.

## Rutas

| Ruta | Comportamiento |
| --- | --- |
| `/` | Lista de restaurantes y controles principales. |
| `/buscar` | Lista con el campo de búsqueda activo. |
| `/nuevo` | Formulario para registrar un restaurante. |

Las tres rutas están conectadas actualmente al componente `Home` en `src/App.jsx`. Ese componente decide qué vista mostrar según la ruta. Los componentes `src/pages/Search.jsx` y `src/pages/NewRestaurant.jsx` están en el repositorio, pero no se renderizan desde las rutas actuales.

## Datos de restaurante

Los documentos de la colección `restaurants` pueden contener:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `name` | Texto | Nombre. |
| `desc` | Texto | Descripción o especialidad. |
| `addr` | Texto | Dirección. |
| `img` | Texto | URL de la imagen. |
| `rating` | Número | Calificación mostrada en estrellas. |
| `createdAt` | Texto ISO | Fecha de creación asignada al guardar desde el formulario. |

Al leer documentos, la interfaz añade el identificador de Firestore como `id`, que utiliza posteriormente para actualizarlos.

## Estructura del proyecto

```text
.
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
├── public/
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── components/
    │   └── Navbar.jsx
    ├── pages/
    │   ├── home.jsx
    │   ├── home.css
    │   ├── Search.jsx
    │   └── NewRestaurant.jsx
    ├── firebase/
    │   └── firebaseConfig.js
    ├── services/
    │   ├── restaurantfirebase.js
    │   └── restauranteservice.js
    └── styles/
        └── styles.css
```

- `src/main.jsx`: monta React, activa `React.StrictMode` e importa los estilos globales.
- `src/App.jsx`: configura React Router, la barra de navegación y las rutas.
- `src/components/Navbar.jsx`: encabezado de la aplicación.
- `src/pages/home.jsx`: flujo activo de listado, búsqueda, alta, lectura/escritura en Firestore y respaldo local.
- `src/pages/home.css` y `src/styles/styles.css`: estilos de la vista, el formulario y la página.
- `src/firebase/firebaseConfig.js`: configuración e inicialización del cliente Firebase.
- `src/services/`: servicios auxiliares que no están conectados al flujo activo. `restauranteservice.js` usa la clave local `restaurants`, distinta de `restaurantes_locales`; no debe confundirse con el respaldo que usa la pantalla principal.
- `public/`: recursos estáticos servidos directamente por Vite.

## Comandos

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Compila la aplicación para producción en `dist/`. |
| `npm run preview` | Sirve localmente la compilación existente en `dist/`; ejecuta antes `npm run build`. |
| `npm run lint` | Ejecuta ESLint sobre el proyecto. |

No hay un comando ni una suite de pruebas automatizadas definidos actualmente en `package.json`.

## Limitaciones conocidas

- No hay inicio de sesión, perfiles, roles ni una pantalla para administrar permisos.
- No se pueden editar ni eliminar restaurantes desde la interfaz.
- Las imágenes se proporcionan mediante URL; no se cargan archivos a Firebase Storage.
- Los restaurantes de ejemplo se mantienen en el código y no se crean automáticamente en Firestore.
- El respaldo local solo se activa para una creación que falla con `permission-denied`; no es una sincronización general ni sustituye a Firestore.
- No hay una pantalla personalizada para rutas inexistentes.
- El título y el favicon de `index.html` todavía son los valores genéricos de Vite.

## Solución de problemas

### PowerShell bloquea `npm.ps1`

Usa `npm.cmd` en lugar de `npm`:

```powershell
npm.cmd ci
npm.cmd run dev
```

### No aparecen restaurantes de Firestore

Verifica la configuración en `src/firebase/firebaseConfig.js`, que Firestore esté habilitado y que sus reglas permitan la lectura. Si falla la lectura, la pantalla principal recurre a los restaurantes de ejemplo y a los datos locales disponibles.

### No se puede guardar o calificar

Revisa las reglas de Firestore y los errores de la consola del navegador. La creación remota y la actualización de calificaciones necesitan permisos válidos. La calificación de un restaurante de ejemplo puede fallar porque no existe un documento remoto con su identificador.

### El servidor no responde

Confirma que `npm run dev` siga activo en la terminal y abre la dirección exacta que Vite imprimió. Si cambiaste dependencias, detén y vuelve a iniciar el servidor.
