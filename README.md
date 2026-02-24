# 🛍 MiniShop

MiniShop es una aplicación web básica de una tienda ficticia desarrollada con Node.js, Express y Handlebars.

## 🚀 Tecnologías utilizadas

- Node.js
- Express
- Express-Handlebars
- HTML5
- CSS3

## 📌 Funcionalidades

- Renderizado dinámico de productos.
- Uso de {{#each}} y {{#if}} en Handlebars.
- Layout principal con partials reutilizables.
- Formulario de contacto con método POST.
- Página de confirmación dinámica.
- Helper personalizado (mayusculas).
- Manejo de método no permitido (HTTP 405).
- Archivos estáticos (CSS e imágenes).

## 📂 Estructura del proyecto

```
minishop/
│
├── app.js
├── public/
│   ├── css/
│   └── img/
└── views/
    ├── layouts/
    ├── partials/
    ├── home.handlebars
    ├── about.handlebars
    ├── contact.handlebars
    └── success.handlebars
```

## ▶️ Instalación y uso

1. Instalar dependencias:

```
npm install
```

2. Ejecutar el servidor:

```
node app.js
```

3. Abrir en el navegador:

```
http://localhost:3000
```
