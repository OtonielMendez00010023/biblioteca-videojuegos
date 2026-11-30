# Universidad Centroamericana José Simeón Cañas

## Departamento de Ingeniería y Arquitectura

### Ingeniería Informática

**Catedrático:** Miguel Ernesto Rivas Serrano

**Integrantes:**

-   Diego Otoniel Méndez Cabrera (00010023)
-   Steven Junfeng Chen Zhong (00091523)
-   Daniel Alexander Sermeño Chinchilla (00030022)
-   Josué Francisco Peña Duran (00191233)
-   Darwin Enrique Ortiz Sandoval (00042223)

# LEVEL --- Biblioteca y compraventa de videojuegos

## Descripción del proyecto y roles

LEVEL es una aplicación web para la gestión de un catálogo y compraventa
de videojuegos. El sistema permite registrar usuarios, consultar un
catálogo, publicar videojuegos, administrar inventario, realizar
compras, generar facturas y gestionar una biblioteca personal de
videojuegos adquiridos.

El proyecto está dividido en un frontend web y un backend API REST
conectado a PostgreSQL. La base de datos se ejecuta mediante Docker
Compose para facilitar la configuración local.

### Alcance funcional

El sistema contempla tres roles principales:

  -----------------------------------------------------------------------
  Rol                                 Funciones principales
  ----------------------------------- -----------------------------------
  **COMPRADOR**                       Registrarse, iniciar sesión,
                                      consultar el catálogo, agregar
                                      videojuegos al flujo de compra,
                                      realizar checkout, consultar sus
                                      facturas y gestionar su biblioteca.

  **VENDEDOR**                        Consultar el catálogo, publicar
                                      videojuegos, modificar y retirar
                                      sus propios videojuegos y consultar
                                      sus ventas.

  **ADMINISTRADOR**                   Administrar usuarios, consultar el
                                      catálogo,
                                      publicar/modificar/eliminar
                                      videojuegos y consultar las ventas
                                      de la plataforma.
  -----------------------------------------------------------------------

El registro público solo permite crear cuentas con los roles `COMPRADOR`
o `VENDEDOR`. El rol `ADMINISTRADOR` se crea mediante la configuración
inicial del sistema.

## Requisitos funcionales

### RF-01 --- Registro de usuarios

El sistema debe permitir registrar usuarios proporcionando nombre,
apellido, correo, contraseña y, opcionalmente, el rol permitido.

Los roles disponibles para registro público son:

-   COMPRADOR
-   VENDEDOR

La contraseña se almacena como hash bcrypt.

### RF-02 --- Inicio de sesión

El usuario debe poder autenticarse mediante correo y contraseña. Si las
credenciales son válidas, el backend genera un JWT con una vigencia de 8
horas y devuelve el rol del usuario.

### RF-03 --- Autorización por roles

El backend debe proteger las operaciones según el rol autenticado.

-   `COMPRADOR`: operaciones de compra y biblioteca.
-   `VENDEDOR`: publicación y administración de sus videojuegos y
    consulta de sus ventas.
-   `ADMINISTRADOR`: funciones administrativas y consulta global de
    ventas.

### RF-04 --- Consulta del catálogo

Los usuarios autenticados pueden consultar los videojuegos activos,
incluyendo información como título, estudio, precio, stock, imagen,
vendedor y categorías.

### RF-05 --- Publicación de videojuegos

Los vendedores y administradores pueden publicar videojuegos indicando,
entre otros datos:

-   título;
-   descripción;
-   estudio;
-   tagline;
-   precio;
-   stock;
-   imagen;
-   categorías;
-   plataformas.

### RF-06 --- Administración de videojuegos

Los vendedores pueden modificar o retirar sus propios videojuegos. El
administrador puede modificar o retirar videojuegos sin estar limitado
al propietario.

La eliminación de videojuegos se implementa como borrado lógico: el
estado pasa a `INACTIVO`.

### RF-07 --- Gestión de compras

El comprador puede realizar el checkout de uno o varios videojuegos.

Durante el checkout, el backend:

1.  valida que los videojuegos existan y estén activos;
2.  obtiene el precio directamente de la base de datos;
3.  verifica el stock;
4.  calcula el subtotal;
5.  registra la compra;
6.  registra sus detalles;
7.  descuenta el inventario;
8.  genera la factura;
9.  confirma las operaciones mediante una transacción SQL.

### RF-08 --- Métodos de pago de demostración

El sistema permite seleccionar:

-   `TARJETA`
-   `BITCOIN`

El flujo es exclusivamente de demostración/laboratorio y no procesa
pagos financieros reales.

### RF-09 --- Generación de facturas

Después de una compra se genera una factura asociada a la compra, con
número de factura, fecha de emisión, subtotal, total y estado.

### RF-10 --- Consulta de ventas

El administrador puede consultar las ventas de la plataforma. El
vendedor puede consultar las ventas relacionadas con los videojuegos que
publicó.

### RF-11 --- Biblioteca personal

El comprador puede reclamar los videojuegos de una compra completada y
agregarlos a su biblioteca.

La base de datos impide que el mismo usuario registre dos veces el mismo
videojuego en su biblioteca.

### RF-12 --- Administración de usuarios

El administrador puede consultar usuarios y cambiar su estado entre:

-   `ACTIVO`
-   `BLOQUEADO`
-   `INACTIVO`

No puede modificar su propia cuenta mediante esta operación ni modificar
una cuenta con rol de administrador.

## Arquitectura

El sistema utiliza una arquitectura web de tres componentes principales:

1.  **Frontend:** aplicación React ejecutada mediante Vite.
2.  **Backend:** API REST desarrollada con Node.js, Express y
    TypeScript.
3.  **Base de datos:** PostgreSQL 17 ejecutado en Docker.

El frontend consume el backend mediante HTTP/JSON. El backend utiliza
`pg` para conectarse a PostgreSQL.

### Flujo general

``` text
Usuario
   |
   v
Frontend LEVEL
React + TypeScript + Vite
   |
   | HTTP/JSON + JWT
   v
Backend API
Node.js + Express + TypeScript
   |
   | SQL
   v
PostgreSQL 17
Docker Compose
```

### Autenticación y autorización

El backend utiliza JWT para mantener la identidad autenticada. El token
contiene el identificador del usuario y su rol.

Las rutas protegidas utilizan:

-   `verifyToken`: valida el JWT.
-   `authorizeRoles(...)`: comprueba que el rol esté autorizado para la
    operación.

## Tecnologías

### Frontend

-   React 19
-   TypeScript
-   Vite 8
-   Axios
-   Tailwind CSS 4
-   `@tailwindcss/vite`

### Backend

-   Node.js
-   Express 5
-   TypeScript
-   `pg`
-   bcrypt
-   jsonwebtoken
-   cors
-   dotenv
-   tsx

### Base de datos e infraestructura

-   PostgreSQL 17
-   Docker
-   Docker Compose
-   SQL

### Control de versiones

-   Git
-   GitHub
-   Rama de trabajo `develop`

## Base de Datos

La base de datos se denomina `level_db` y utiliza PostgreSQL 17.

El módulo de base de datos contiene scripts SQL de inicialización y
configuración mediante Docker Compose.

### Tablas

El diseño documentado en el repositorio contempla las siguientes tablas:

  -----------------------------------------------------------------------
  Tabla                               Función
  ----------------------------------- -----------------------------------
  `roles`                             Roles disponibles del sistema.

  `usuarios`                          Datos de los usuarios y su rol.

  `videojuegos`                       Catálogo, precios, stock y estado
                                      de los videojuegos.

  `categorias`                        Categorías disponibles.

  `videojuego_categoria`              Relación muchos-a-muchos entre
                                      videojuegos y categorías.

  `carritos`                          Carrito asociado a un usuario.

  `detalle_carrito`                   Videojuegos y cantidades del
                                      carrito.

  `compras`                           Compras realizadas por usuarios.

  `detalle_compra`                    Videojuegos incluidos en cada
                                      compra.

  `facturas`                          Facturas asociadas a las compras.

  `biblioteca`                        Videojuegos adquiridos por los
                                      usuarios.

  `pagos_demo`                        Referencias ficticias utilizadas
                                      exclusivamente para el laboratorio
                                      de seguridad.
  -----------------------------------------------------------------------

### Integridad

Se utilizan:

-   `PRIMARY KEY`;
-   `FOREIGN KEY`;
-   `UNIQUE`;
-   `CHECK`;
-   `DEFAULT`;
-   índices;
-   transacciones SQL.

La tabla `biblioteca` utiliza claves foráneas compuestas para relacionar
correctamente el usuario y el videojuego con la compra correspondiente.

La base de datos también implementa una función y un trigger para
impedir múltiples administradores.

### Persistencia

Docker Compose utiliza el volumen `level_data` para conservar los datos
de PostgreSQL.

Los scripts SQL de `database/sql/` se ejecutan automáticamente durante
la inicialización de una base de datos vacía. Si el volumen ya fue
inicializado, modificar un script SQL no hace que se ejecute nuevamente
de forma automática.

## Estructura de Carpetas

``` text
biblioteca-videojuegos-develop/
│
├── README.md
├── .gitignore
│
├── backend/
│   ├── README.md
│   ├── env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   │
│   └── src/
│       ├── server.ts
│       │
│       ├── config/
│       │   └── database.ts
│       │
│       ├── controllers/
│       │   ├── authController.ts
│       │   ├── gameController.ts
│       │   ├── invoiceController.ts
│       │   ├── libraryController.ts
│       │   └── purchaseController.ts
│       │
│       ├── middlewares/
│       │   └── authMiddleware.ts
│       │
│       ├── routes/
│       │   ├── authRoutes.ts
│       │   ├── gameRoutes.ts
│       │   ├── invoiceRoutes.ts
│       │   ├── libraryRoutes.ts
│       │   └── purchaseRoutes.ts
│       │
│       └── services/
│           └── adminSeed.ts
│
└── LEVEL/
    ├── README.md
    ├── package.json
    ├── package-lock.json
    ├── pnpm-lock.yaml
    ├── tsconfig.json
    ├── vite.config.ts
    ├── index.html
    │
    ├── public/
    │
    ├── database/
    │   ├── README.md
    │   ├── docker-compose.yml
    │   ├── env.example
    │   ├── assets/
    │   └── sql/
    │       ├── 01_roles_usuario.sql
    │       ├── 02_videojuegos.sql
    │       ├── 03_carritos.sql
    │       ├── 04_compras.sql
    │       ├── 05_facturas.sql
    │       ├── 06_biblioteca.sql
    │       ├── 07_seed_catalogo.sql
    │       ├── 08_pagos_demo.sql
    │       ├── 09_plataformas.sql
    │       └── 10_seed_imagenes.sh
    │
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── index.css
        ├── *.css
        ├── vite-env.d.ts
        │
        └── services/
            ├── api.ts
            ├── authService.ts
            ├── commerceService.ts
            ├── gameService.ts
            ├── invoiceService.ts
            ├── libraryService.ts
            └── purchaseService.ts
```

## Diagrama de Arquitectura

``` text
                         ┌─────────────────────┐
                         │      Usuario        │
                         │ Comprador/Vendedor  │
                         │    Administrador    │
                         └──────────┬──────────┘
                                    │
                                    │ HTTPS/HTTP
                                    │ JSON + JWT
                                    v
                    ┌─────────────────────────────┐
                    │       LEVEL Frontend        │
                    │ React + TypeScript + Vite   │
                    │ Axios + Tailwind CSS        │
                    └──────────────┬──────────────┘
                                   │
                                   │ REST API
                                   v
                    ┌─────────────────────────────┐
                    │       LEVEL Backend         │
                    │ Node.js + Express + TS      │
                    │                             │
                    │ Auth / Roles / Games        │
                    │ Purchases / Invoices        │
                    │ Library                     │
                    └──────────────┬──────────────┘
                                   │
                                   │ SQL / pg
                                   v
                    ┌─────────────────────────────┐
                    │      PostgreSQL 17          │
                    │                             │
                    │ Usuarios / Roles            │
                    │ Videojuegos / Categorías    │
                    │ Compras / Facturas          │
                    │ Biblioteca / Pagos demo     │
                    └──────────────┬──────────────┘
                                   │
                                   │
                         ┌─────────v─────────┐
                         │ Docker Compose    │
                         │ volumen level_data│
                         └───────────────────┘
```

## Guía de instalación y despliegue

### Requisitos previos

Se requiere:

-   Node.js 18 o superior;
-   Git;
-   Docker Desktop;
-   Docker Compose;
-   acceso a una terminal.

### 1. Obtener el proyecto

``` bash
git clone https://github.com/OtonielMendez00010023/biblioteca-videojuegos.git
cd biblioteca-videojuegos
git checkout develop
```

### 2. Configurar la base de datos

Entrar a:

``` bash
cd LEVEL/database
```

Crear `.env` tomando como referencia `env.example`.

Ejemplo:

``` env
DB_USER=postgres
DB_PASSWORD=CAMBIAR_POR_UNA_CLAVE_SEGURA
DB_NAME=level_db

ADMIN_NOMBRE=Administrador
ADMIN_APELLIDO=LEVEL
ADMIN_CORREO=admin@example.com
ADMIN_PASSWORD_HASH=HASH_BCRYPT
```

El valor de `ADMIN_PASSWORD_HASH` debe ser un hash bcrypt válido.

### 3. Iniciar PostgreSQL

Desde `LEVEL/database`:

``` bash
docker compose config -q
docker compose up -d
docker compose ps
```

PostgreSQL queda publicado localmente en:

``` text
Host: localhost
Puerto: 5433
Base de datos: level_db
```

El contenedor utiliza internamente el puerto `5432`.

### 4. Configurar el backend

Entrar a:

``` bash
cd ../../backend
```

Crear `.env`:

``` env
PORT=3000
DB_USER=postgres
DB_PASSWORD=LA_MISMA_CLAVE_DE_LA_BD
DB_HOST=localhost
DB_PORT=5433
DB_NAME=level_db
JWT_SECRET=CAMBIAR_POR_UN_SECRETO_SEGURO

ADMIN_NOMBRE=Administrador
ADMIN_APELLIDO=LEVEL
ADMIN_CORREO=admin@example.com
ADMIN_PASSWORD_HASH=HASH_BCRYPT
```

Instalar dependencias:

``` bash
npm install
```

Iniciar el backend en desarrollo:

``` bash
npm run dev
```

La API queda disponible en:

``` text
http://localhost:3000
```

### 5. Configurar el frontend

Entrar a:

``` bash
cd ../LEVEL
```

Instalar dependencias:

``` bash
npm install
```

Iniciar Vite:

``` bash
npm run dev
```

Vite mostrará la dirección local del frontend en la terminal.

### 6. Compilación

Frontend:

``` bash
npm run build
```

Backend:

``` bash
npm run build
npm start
```

## Usuarios y credenciales de prueba para cada rol

Por seguridad y reproducibilidad, las credenciales no se fijan en este
documento. El proyecto permite crear las cuentas de prueba siguiendo
estos procedimientos.

### Administrador

El administrador inicial se crea mediante variables de entorno.

En `LEVEL/database/.env` o en la configuración utilizada por Docker
Compose deben definirse:

``` env
ADMIN_NOMBRE=Administrador
ADMIN_APELLIDO=LEVEL
ADMIN_CORREO=admin@example.com
ADMIN_PASSWORD_HASH=HASH_BCRYPT
```

El hash debe corresponder a la contraseña que se desea utilizar.

El backend verifica que exista un administrador. Si no existe,
`adminSeed.ts` crea la cuenta utilizando `ADMIN_NOMBRE`,
`ADMIN_APELLIDO`, `ADMIN_CORREO` y `ADMIN_PASSWORD_HASH`.

No se debe colocar una contraseña en texto plano en
`ADMIN_PASSWORD_HASH`.

### Comprador

El comprador puede crearse desde el formulario de registro de la
aplicación o mediante `POST /api/auth/register`.

Ejemplo de cuerpo:

``` json
{
  "nombre": "Comprador",
  "apellido": "Prueba",
  "correo": "comprador@prueba.local",
  "password": "CAMBIAR_CONTRASEÑA",
  "rol": "COMPRADOR"
}
```

### Vendedor

El vendedor se puede crear desde el mismo mecanismo de registro público.

Ejemplo:

``` json
{
  "nombre": "Vendedor",
  "apellido": "Prueba",
  "correo": "vendedor@prueba.local",
  "password": "CAMBIAR_CONTRASEÑA",
  "rol": "VENDEDOR"
}
```

El backend solo acepta `COMPRADOR` y `VENDEDOR` para el registro
público. No se debe intentar registrar un administrador mediante este
endpoint.

### Recomendación para las pruebas

Utilizar correos diferentes para cada cuenta de prueba y registrar las
contraseñas en un lugar seguro del equipo. No utilizar credenciales de
producción ni datos financieros reales.

## Evidencia visual y flujos de uso

La aplicación implementa interfaces para los principales flujos del
sistema. La evidencia visual final debe capturarse desde la ejecución de
la versión entregada para que las imágenes correspondan exactamente a la
versión evaluada.

### Flujo de autenticación

``` text
Registro / Login
       |
       v
Validación de credenciales
       |
       v
JWT + rol
       |
       v
Acceso a las funciones autorizadas
```

### Flujo de compra

``` text
Catálogo
   |
   v
Selección de videojuegos
   |
   v
Carrito / checkout
   |
   v
Método de pago de demostración
   |
   v
Validación de precio y stock
   |
   v
Transacción SQL
   |
   +--> Compra
   +--> Detalles
   +--> Descuento de stock
   +--> Factura
   |
   v
Compra completada
   |
   v
Biblioteca
```

### Flujo de vendedor

``` text
Login como VENDEDOR
        |
        v
Catálogo / panel de vendedor
        |
        +--> Publicar videojuego
        |
        +--> Modificar videojuego propio
        |
        +--> Retirar videojuego propio
        |
        +--> Consultar ventas
```

### Flujo de administrador

``` text
Login como ADMINISTRADOR
        |
        v
Panel administrativo
        |
        +--> Consultar usuarios
        |
        +--> Cambiar estado de usuarios
        |
        +--> Administrar videojuegos
        |
        +--> Consultar ventas
```

### Evidencias recomendadas para la entrega

Para completar la evidencia visual de la entrega se recomienda incluir
capturas de:

1.  pantalla de inicio/login;
2.  registro de comprador;
3.  registro de vendedor;
4.  catálogo;
5.  publicación de videojuego;
6.  modificación o retiro de videojuego;
7.  carrito/checkout;
8.  selección del método de pago de demostración;
9.  factura generada;
10. biblioteca del comprador;
11. panel del vendedor;
12. panel del administrador;
13. gestión de usuarios;
14. evidencia de la vulnerabilidad IDOR;
15. evidencia de la funcionalidad de pagos de demostración.

Las capturas deben mostrar únicamente datos de prueba.

## Recorrido por rol

### Rol: COMPRADOR

1.  Registrarse como comprador.
2.  Iniciar sesión.
3.  Consultar el catálogo.
4.  Seleccionar videojuegos.
5.  Realizar checkout.
6.  Seleccionar un método de pago de demostración.
7.  Introducir una referencia ficticia.
8.  Confirmar la compra.
9.  Obtener la factura.
10. Reclamar los juegos de la compra.
11. Consultar la biblioteca personal.

### Rol: VENDEDOR

1.  Registrarse como vendedor.
2.  Iniciar sesión.
3.  Consultar el catálogo.
4.  Publicar un videojuego.
5.  Definir precio, stock, categorías y plataformas.
6.  Modificar un videojuego propio.
7.  Retirar un videojuego propio.
8.  Consultar sus ventas.

### Rol: ADMINISTRADOR

1.  Iniciar sesión con la cuenta administrativa.
2.  Acceder al panel administrativo.
3.  Consultar usuarios.
4.  Cambiar el estado de usuarios no administradores.
5.  Consultar el catálogo.
6.  Publicar, modificar o retirar videojuegos.
7.  Consultar las ventas globales.

## Vulnerabilidades implementadas

Esta sección documenta únicamente las vulnerabilidades que fueron
implementadas explícitamente como parte del proyecto/laboratorio.

### 1. IDOR --- Broken Object Level Authorization

**Ubicación:** `backend/src/controllers/invoiceController.ts` y
`backend/src/routes/invoiceRoutes.ts`.

La ruta:

``` text
GET /api/facturas/:id
```

requiere autenticación mediante JWT, pero el controlador obtiene la
factura únicamente utilizando el identificador proporcionado en la URL:

``` sql
WHERE f.id_factura = $1
```

No existe una condición que compruebe que la factura pertenece al
usuario autenticado.

Por tanto, un usuario autenticado que conozca o pueda obtener otro
`id_factura` puede solicitar el recurso de otro usuario.

Este comportamiento corresponde conceptualmente a **Broken Object Level
Authorization (BOLA)**, denominado **API1:2023** en el OWASP API
Security Top 10. OWASP señala que las APIs que exponen identificadores
de objetos deben aplicar autorización a nivel de objeto en cada función
que accede a datos mediante un identificador proporcionado por el
usuario. citeturn903580search0turn903580search6

**Impacto en el proyecto:** exposición de información de facturación de
otro comprador, incluyendo identificador de usuario, número de factura,
fecha, total y correo del comprador.

### 2. Almacenamiento de referencias de pago de laboratorio

**Ubicación:** `backend/src/controllers/purchaseController.ts` y
`LEVEL/database/sql/08_pagos_demo.sql`.

El proyecto incluye deliberadamente una tabla:

``` text
pagos_demo
```

para almacenar referencias de pago ficticias durante la práctica de
seguridad.

El código crea y utiliza esta tabla durante el checkout:

``` text
metodo_pago
referencia_pago
fecha_registro
```

La propia implementación identifica este componente como:

``` text
SOLO LABORATORIO: vulnerabilidad documentada; no usar datos financieros reales.
```

Por tanto, esta funcionalidad debe considerarse exclusivamente de
laboratorio. No se debe utilizar con números reales de tarjetas, claves
privadas, credenciales bancarias ni otros datos financieros reales.

El frontend valida un formato de demostración para tarjeta y permite
seleccionar `TARJETA` o `BITCOIN`; el backend recibe la referencia y la
almacena en `pagos_demo`.

**Impacto en el proyecto:** si se utilizaran datos financieros reales,
la aplicación estaría almacenando información sensible de pago que no
debe tratarse como si fuera un simple dato de prueba.

**Nota de alcance:** esta documentación no presenta otras observaciones
encontradas durante la revisión del código como vulnerabilidades
implementadas por el equipo.

## Guía de explotación

### 1. IDOR en facturas

**Objetivo de la prueba:** demostrar que un usuario autenticado puede
consultar una factura que no le pertenece.

**Precondiciones:**

-   backend ejecutándose;
-   base de datos inicializada;
-   al menos dos usuarios compradores;
-   al menos una compra/factura asociada a otro comprador;
-   token JWT válido de un usuario distinto del propietario de la
    factura.

**Procedimiento conceptual:**

1.  Iniciar sesión como un comprador de prueba.
2.  Obtener su token JWT.
3.  Identificar un `id_factura` correspondiente a otra cuenta de prueba.
4.  Solicitar:

``` http
GET /api/facturas/{id_factura}
Authorization: Bearer <TOKEN_DEL_COMPRADOR>
```

5.  Observar que el backend devuelve la factura aunque el usuario
    autenticado no sea el propietario.

**Resultado esperado de la prueba vulnerable:**

La respuesta contiene información de la factura perteneciente a otro
usuario, demostrando la ausencia de autorización a nivel de objeto.

**Medida correctiva esperada:**

La consulta debe asociar la factura con el usuario autenticado, por
ejemplo verificando la relación entre `facturas`, `compras` y
`req.user.id` antes de devolver el recurso.

### 2. Referencia de pago de laboratorio

Esta prueba debe ejecutarse únicamente con datos ficticios.

1.  Crear una compra de prueba.
2.  Seleccionar `TARJETA` o `BITCOIN`.
3.  Utilizar una referencia ficticia, nunca una tarjeta o credencial
    real.
4.  Completar el checkout.
5.  Verificar en la base de datos de laboratorio la existencia de la
    referencia en `pagos_demo`.

El objetivo es demostrar el flujo de almacenamiento diseñado para el
laboratorio, no probar un sistema de pagos real.

## Matriz de vulnerabilidad

  -----------------------------------------------------------------------------------------------------------------------------
  ID         Vulnerabilidad   Ubicación                 Categoría de     Actor         Impacto        Evidencia
                                                        referencia       requerido                    
  ---------- ---------------- ------------------------- ---------------- ------------- -------------- -------------------------
  V-01       IDOR / BOLA en   `GET /api/facturas/:id`   OWASP API1:2023  Usuario       Acceso a       Controlador
             consulta de                                --- Broken       autenticado   información de `getInvoiceById()`
             facturas                                   Object Level                   facturación de 
                                                        Authorization                  otro usuario   

  V-02       Almacenamiento   `pagos_demo` / checkout   Vulnerabilidad   Usuario       Riesgo de      `purchaseController.ts` y
             de referencias                             de laboratorio   autenticado   exposición si  `08_pagos_demo.sql`
             de pago de                                 documentada por  con acceso al se             
             laboratorio                                el proyecto      checkout      introdujeran   
                                                                                       datos          
                                                                                       financieros    
                                                                                       reales         
  -----------------------------------------------------------------------------------------------------------------------------

La clasificación de V-01 se basa en OWASP API Security Top 10 2023.
OWASP mantiene actualmente el Top 10 de aplicaciones web en su edición
2025; para este proyecto, la clasificación específica de la API se
expresa mediante el API Security Top 10 2023.
citeturn903580search2turn903580search5

## Flujo de trabajo en GitHub

El repositorio utiliza Git y contiene una rama de trabajo denominada:

``` text
develop
```

La documentación del backend indica obtener el repositorio y cambiar a
`develop`:

``` bash
git clone https://github.com/OtonielMendez00010023/biblioteca-videojuegos.git
cd biblioteca-videojuegos/backend
git checkout develop
```

### Flujo documentado

``` text
Repositorio GitHub
       |
       v
     develop
       |
       v
Desarrollo frontend/backend/BD
       |
       v
Pruebas locales
       |
       v
Commit
       |
       v
Push
       |
       v
Revisión / integración
```

### Componentes versionados

El repositorio mantiene conjuntamente:

-   frontend;
-   backend;
-   scripts SQL;
-   configuración Docker;
-   documentación;
-   archivos de configuración y dependencias.

### Recomendaciones para el flujo de entrega

-   Mantener las modificaciones de desarrollo en la rama de trabajo
    correspondiente.
-   Evitar subir archivos `.env`.
-   No subir contraseñas, secretos JWT ni hashes que no sean necesarios
    para la entrega.
-   Revisar cambios antes de hacer `commit`.
-   Mantener los scripts de base de datos sincronizados con el código
    backend.
-   Probar frontend, backend y base de datos antes de integrar cambios.

## Referencias técnicas

-   OWASP Foundation. **OWASP Top 10 --- edición 2025.** Se utiliza como
    referencia general para riesgos de seguridad de aplicaciones web.
    citeturn903580search2
-   OWASP Foundation. **OWASP API Security Top 10 --- edición 2023.** Se
    utiliza para la clasificación específica de la vulnerabilidad
    IDOR/BOLA del proyecto. citeturn903580search0turn903580search6
-   OWASP Developer Guide. **API Top 10.** Documenta las categorías de
    riesgos de seguridad específicas de APIs y sus controles generales.
    citeturn903580search1

## Nota sobre la evidencia de la entrega

El código fuente y los scripts del repositorio constituyen la fuente
primaria para la descripción técnica de este documento. Las capturas de
pantalla deben obtenerse de la versión final ejecutada del proyecto y
añadirse en los espacios correspondientes de la entrega para demostrar
visualmente los flujos descritos.
