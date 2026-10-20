# 🏫 Instituto Técnico App

**Instituto Técnico App** es una plataforma web institucional desarrollada con [Astro](https://astro.build/) para centralizar información, servicios académicos y comunicación con la comunidad educativa. El sitio permite mostrar noticias, novedades, servicios y formularios para gestionar solicitudes de la institución de manera rápida y clara.

🔗 **Demo:** [https://instituto-tecnico.vercel.app/](https://instituto-tecnico.vercel.app/)

---

## ✨ Características

- Diseño responsive y adaptado a dispositivos móviles.
- Interfaz institucional moderna y enfocada en la experiencia del usuario.
- Sección de servicios con formularios para solicitudes y trámites académicos.
- Publicación de noticias y novedades del instituto.
- Gestión de contenido con archivos Markdown para información institucional.
- Rutas dinámicas y páginas optimizadas para rendimiento con Astro.
- Integración con servicios backend para almacenamiento y manejo de solicitudes.

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|---|---|
| [Astro](https://astro.build/) | Framework principal para la construcción del sitio y generación de páginas estáticas |
| [React](https://react.dev/) | Componentes interactivos y formularios complejos |
| [Tailwind CSS](https://tailwindcss.com/) | Estilos y diseño responsivo |
| [Formik](https://formik.org/) | Manejo de formularios y validaciones |
| [Mongoose](https://mongoosejs.com/) | Modelado y conexión con MongoDB |
| [Zustand](https://zustand-demo.pmnd.rs/) | Estado global para la UI y modales |
| [SweetAlert2](https://sweetalert2.github.io/) | Alertas y feedback al usuario |
| [Vercel](https://vercel.com/) | Despliegue y hosting del proyecto |

---

## 📸 Vista previa

![Instituto Técnico Preview](./public/captures/1.Home.jpeg)

![Instituto Técnico Preview](./public/captures/2.Services.jpeg)

![Instituto Técnico Preview](./public/captures/3.Notifications.png)

![Instituto Técnico Preview](./public/captures/4.News.jpeg)

![Instituto Técnico Preview](./public/captures/5.Info.jpeg)

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/GiovannyLG21/InstitutoTecnico.git
cd InstitutoTecnico
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Iniciar el servidor de desarrollo

```bash
npm run dev
```

El proyecto estará disponible en:

```bash
http://localhost:4321
```

---

## 📦 Build de producción

Para generar la versión optimizada para producción:

```bash
npm run build
```

Para previsualizar el build localmente:

```bash
npm run preview
```

---

## 📁 Estructura del proyecto

```bash
InstitutoTecnico/
├── public/                  # Recursos estáticos y archivos públicos
│   ├── favicon.svg
│   ├── notice1.png
│   ├── notice2.png
│   ├── notice3.png
│   └── ...
├── src/
│   ├── api/                 # Configuración y modelos de la API
│   │   ├── config/
│   │   ├── models/
│   │   └── ...
│   ├── assets/              # Iconos, logos e imágenes del sitio
│   ├── components/          # Componentes reutilizables, formularios y tarjetas
│   ├── content/             # Contenido editorial en Markdown
│   │   ├── notices/
│   │   └── updates/
│   ├── layouts/             # Layouts globales
│   ├── pages/               # Páginas del sitio (inicio, servicios, noticias, novedades, contacto)
│   ├── store/               # Estado global con Zustand
│   ├── styles/              # Estilos globales y animaciones
│   └── ...
├── astro.config.mjs
├── package.json
├── tsconfig.json
├── README.md
└── ...
```

--- 

## 👨‍💻 Autor

Giovanny Ladino

- GitHub: https://github.com/GiovannyLG21
- Demo: https://instituto-tecnico.vercel.app/

---

## 📄 Licencia

Este proyecto está publicado bajo la licencia MIT.