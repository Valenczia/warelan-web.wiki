Documentación Técnica Extendida

1. Introducción
Este Wiki complementa el archivo README.md, proporcionando documentación detallada sobre los módulos, flujos, pruebas y arquitectura del portal web interno de Warelan.

2. Detalle por módulo
Módulo Visitante
Acceso público a las tarjetas visuales organizadas por categoría.

Navegación simple mediante enlaces a guías paso a paso.

Diseño responsivo para computadoras, tablets y móviles.

No se requiere autenticación ni backend.

Componentes clave: index.html, CSS modular y manuales/*.html.

Módulo Administrador (etapa no implementada, previsto en roadmap)
Capacidad de crear, editar o eliminar tarjetas desde una vista privada.

Posible autenticación básica o uso de CMS ligero.

Panel CRUD para gestión de contenidos internos.

3. Flujo de integración CI/CD
Configuración Travis CI
Archivo .travis.yml con configuración básica:

yaml
language: java
jdk:
  - openjdk17

script:
  - mvn clean verify
Travis ejecuta pruebas JUnit automáticamente al realizar push.

Los resultados determinan si el código puede desplegarse.

El estado del build se muestra como badge en el README.md.

4. Diseño técnico
Estructura del repositorio
├── index.html
├── /manuales
│   ├── categoria1.html
│   └── categoria2.html
├── /assets
│   ├── /img
│   └── /css
├── .travis.yml
├── pom.xml
└── README.md
Convenciones usadas
HTML semántico (<section>, <article>, <nav>)

CSS modular para escalabilidad

Nombres de archivo en inglés sin espacios

Uso de Flexbox y Media Queries para diseño responsivo

Inclusión de etiquetas aria-label para accesibilidad básica

5. Pruebas técnicas
Pruebas JUnit (simulación de lógica en etapa backend futura)
Verificación de estructura de carpetas

Tests de compilación con Maven

Casos base para futuras pruebas de rutas y persistencia

6. Capturas de evidencia
Las siguientes evidencias visuales validan el funcionamiento técnico del sistema:

Vista general del portal en escritorio y móvil

Resultado exitoso de pruebas en Travis CI

Estructura HTML de las tarjetas por categoría

Navegación entre secciones funcionales

7. Escalabilidad prevista
En el roadmap del proyecto se considera:

Incorporar backend con autenticación para administrador

Panel CRUD con base de datos (PostgreSQL o Firebase)

Sistema de búsqueda por palabra clave

Filtrado por categorías o etiquetas

Estadísticas de uso interno

8. Glosario técnico
Término	Definición
CI/CD	Integración continua / entrega continua
CRUD	Create, Read, Update, Delete
Travis CI	Plataforma de automatización de pruebas
JUnit	Framework para pruebas unitarias en Java
Responsive	Diseño adaptable a distintos dispositivos📘 Documentación Técnica Extendida
1. Introducción
Este Wiki complementa el archivo README.md, proporcionando documentación detallada sobre los módulos, flujos, pruebas y arquitectura del portal web interno de Warelan.

2. Detalle por módulo
Módulo Visitante
Acceso público a las tarjetas visuales organizadas por categoría.

Navegación simple mediante enlaces a guías paso a paso.

Diseño responsivo para computadoras, tablets y móviles.

No se requiere autenticación ni backend.

Componentes clave: index.html, CSS modular y manuales/*.html.

Módulo Administrador (etapa no implementada, previsto en roadmap)
Capacidad de crear, editar o eliminar tarjetas desde una vista privada.

Posible autenticación básica o uso de CMS ligero.

Panel CRUD para gestión de contenidos internos.

3. Flujo de integración CI/CD
Configuración Travis CI
Archivo .travis.yml con configuración básica:

yaml
language: java
jdk:
  - openjdk17

script:
  - mvn clean verify
Travis ejecuta pruebas JUnit automáticamente al realizar push.

Los resultados determinan si el código puede desplegarse.

El estado del build se muestra como badge en el README.md.

4. Diseño técnico
Estructura del repositorio
├── index.html
├── /manuales
│   ├── categoria1.html
│   └── categoria2.html
├── /assets
│   ├── /img
│   └── /css
├── .travis.yml
├── pom.xml
└── README.md
Convenciones usadas
HTML semántico (<section>, <article>, <nav>)

CSS modular para escalabilidad

Nombres de archivo en inglés sin espacios

Uso de Flexbox y Media Queries para diseño responsivo

Inclusión de etiquetas aria-label para accesibilidad básica

5. Pruebas técnicas
Pruebas JUnit (simulación de lógica en etapa backend futura)
Verificación de estructura de carpetas

Tests de compilación con Maven

Casos base para futuras pruebas de rutas y persistencia

6. Capturas de evidencia
Las siguientes evidencias visuales validan el funcionamiento técnico del sistema:

Vista general del portal en escritorio y móvil

Resultado exitoso de pruebas en Travis CI

Estructura HTML de las tarjetas por categoría

Navegación entre secciones funcionales

7. Escalabilidad prevista
En el roadmap del proyecto se considera:

Incorporar backend con autenticación para administrador

Panel CRUD con base de datos (PostgreSQL o Firebase)

Sistema de búsqueda por palabra clave

Filtrado por categorías o etiquetas

Estadísticas de uso interno

8. Glosario técnico
Término	Definición
CI/CD	Integración continua / entrega continua
CRUD	Create, Read, Update, Delete
Travis CI	Plataforma de automatización de pruebas
JUnit	Framework para pruebas unitarias en Java
Responsive	Diseño adaptable a distintos dispositivos
