🍽️ EntrePlazasApp

App de reservas para clientes.

Demo en producción: entre-plazas-app.vercel.app

📖 Descripción

EntrePlazasApp es una plataforma de reservas que conecta a clientes con empresas. Los clientes pueden consultar la oferta disponible y reservar plaza, mientras que las empresas disponen de su propia aplicación para gestionar esas reservas. Todo ello se apoya en una API central.

🗂️ Estructura del repositorio
EntrePlazasApp/
├── EntrePlazas/          # Aplicación para clientes
├── EntrePlazasEmpresa/   # Aplicación para empresas (gestión de reservas)
├── entreplazas-api/      # API / backend
├── package.json
└── package-lock.json
Módulo	Descripción
EntrePlazas	Frontend orientado al cliente final: búsqueda y reserva.
EntrePlazasEmpresa	Frontend orientado a empresas: gestión de plazas y reservas recibidas.
entreplazas-api	Backend que da servicio a ambas aplicaciones.
✨ Funcionalidades

Clientes

Registro e inicio de sesión
Consulta de la oferta disponible
Creación, consulta y cancelación de reservas

Empresas

Acceso al panel de empresa
Gestión de plazas disponibles
Consulta y control de las reservas recibidas

✏️ Ajusta esta lista a las funcionalidades que realmente tengas implementadas.

🛠️ Tecnologías

✏️ Completa con tu stack real. Ejemplo:

Frontend: React / Vite / …
Backend: Node.js / Express / …
Base de datos: …
Despliegue: Vercel
🚀 Instalación y puesta en marcha
Requisitos previos
Node.js (v18 o superior recomendado)
npm
Git
1. Clonar el repositorio
bash
git clone https://github.com/carlitosfc2004/EntrePlazasApp.git
cd EntrePlazasApp
2. Instalar dependencias

Instala las dependencias de cada módulo:

bash
# Raíz del proyecto
npm install

# API
cd entreplazas-api && npm install && cd ..

# App de clientes
cd EntrePlazas && npm install && cd ..

# App de empresas
cd EntrePlazasEmpresa && npm install && cd ..
3. Variables de entorno

Crea un archivo .env en cada módulo que lo necesite. Ejemplo para la API:

env
PORT=3000
DATABASE_URL=
JWT_SECRET=

✏️ Sustituye por las variables que use tu proyecto. No subas nunca tus .env al repositorio.

4. Ejecutar en desarrollo
bash
# API
cd entreplazas-api
npm run dev

# App de clientes (en otra terminal)
cd EntrePlazas
npm run dev

# App de empresas (en otra terminal)
cd EntrePlazasEmpresa
npm run dev

✏️ Comprueba que los scripts (dev, start, …) coinciden con los de tu package.json.

☁️ Despliegue

La aplicación está desplegada en Vercel: entre-plazas-app.vercel.app.

🧭 Roadmap
[ ] Notificaciones de confirmación de reserva
[ ] Valoraciones de clientes
[ ] Panel de estadísticas para empresas
🤝 Contribuir
Haz un fork del proyecto
Crea una rama: git checkout -b feature/nueva-funcionalidad
Haz commit de tus cambios: git commit -m "Añade nueva funcionalidad"
Sube la rama: git push origin feature/nueva-funcionalidad
Abre un Pull Request
👤 Autor

Carlos — @carlitosfc2004
