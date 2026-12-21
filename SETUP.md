# Cómo poner IkoBal en línea (versión pública, gratis)

Necesitas una cuenta de Google y tu cuenta de GitHub. Todo es gratis (plan Spark de Firebase).

## A. Crear el proyecto de Firebase (solo para IkoBal)

1. Entra a https://console.firebase.google.com/ y toca "Crear un proyecto" (o "Add project").
2. Nombre del proyecto: `ikobal-app`. Desactiva Google Analytics. Toca "Crear proyecto".
3. En la pantalla principal toca el ícono `</>` ("Web") para agregar una app web. Nombre: `IkoBal web`. No marques Firebase Hosting. Toca "Registrar app".
4. Te muestra un bloque `const firebaseConfig = { ... }`. Cópialo completo y mándamelo por el chat (no tiene claves secretas, es público por diseño). Yo lo pego en `firebase-config.js`.
5. Menú izquierdo: "Compilación" > "Authentication" > "Comenzar" > pestaña "Método de acceso" > "Correo electrónico/contraseña" > activa la primera opción y guarda.
6. Menú izquierdo: "Compilación" > "Firestore Database" > "Crear base de datos". Elige la ubicación más cercana (por ejemplo `us-east1`) y el modo "Producción". Toca "Crear".
7. En Firestore, pestaña "Reglas". Borra todo y pega el contenido completo del archivo `firestore.rules` de esta carpeta. Toca "Publicar".

## B. Crear el sitio en GitHub

1. Entra a https://github.com/new
2. Repository name: `ikobal`. Público. Toca "Create repository".
3. Entra a https://github.com/EvPanos/ikobal/upload/main
4. Arrastra todos los archivos de esta carpeta (ya descomprimida, los archivos y no la carpeta). Toca "Commit changes".
5. Entra a https://github.com/EvPanos/ikobal/settings/pages
6. En "Branch" elige `main` y la carpeta `/ (root)`. Toca "Save". En 1 o 2 minutos el sitio queda en https://evpanos.github.io/ikobal/
7. Vuelve a Firebase: "Authentication" > "Configuración" > "Dominios autorizados" > "Agregar dominio" > escribe `evpanos.github.io` > "Agregar".

## C. Probar

1. Abre https://evpanos.github.io/ikobal/ en una ventana privada.
2. Toca "Crear cuenta", con un correo de prueba.
3. Llena tus números, toca tu nombre arriba a la derecha > "Mi familia" y escribe el apellido. Debe aparecer junto a IkoBal.

## Antes de ofrecerlo al público

- Registrar la marca IkoBal en la SIC (clases 9, 36 y 42) y revisar los usuarios de redes.
- Política de privacidad y términos de uso (no incluidos todavía).
- Con registro abierto, cualquiera puede crear cuentas. Para frenar el abuso, más adelante se activa Firebase App Check.
