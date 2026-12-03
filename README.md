# 🎰 Casino Virtual

Aplicación web de ruleta europea con cuentas de usuario y **dinero 100% ficticio**. Proyecto académico.

**[Ver demo](https://casino-virtual-e4jo.onrender.com)** (la primera carga puede demorar)

> Es una demo: por favor **no ingreses datos personales reales** (nombre, RUT, correo ni contraseñas que uses en otros sitios).

## Funcionalidades

- Registro e inicio de sesión con JWT y contraseñas hasheadas
- Ruleta europea (0-36): apuestas por número, color, par/impar, bajo/alto, docena y columna
- Depósitos y retiros virtuales
- Saldo e historial de transacciones

## Tecnologías

Node.js · Express · MongoDB (Mongoose) · Handlebars · HTML, CSS y JavaScript

## Ejecutar localmente

Necesitas Node.js y una base de datos MongoDB (por ejemplo, un cluster gratuito de MongoDB Atlas).

```bash
git clone https://github.com/Chrisp-20/ProyectoWeb.git
cd ProyectoWeb/Backend
npm install
```

Crea un archivo `.env` dentro de `Backend/`:

```env
MONGODB_URI=tu_cadena_de_conexion
JWT_SECRET=una_cadena_larga_y_aleatoria
PORT=3000
```

Inicia el servidor:

```bash
node index.js
```

Luego abre http://localhost:3000
