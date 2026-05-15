# Squad Genesis Frontend

Sistema de gestión académica diseñado para facilitar el seguimiento del progreso estudiantil, gestión de solicitudes académicas y visualización interactiva del pensum de estudios.

## Descripción del Proyecto

Squad Genesis es una aplicación web moderna que permite a estudiantes y docentes gestionar aspectos clave de la vida académica universitaria. La plataforma proporciona herramientas intuitivas para:

- **Gestión de Solicitudes Académicas**: Los estudiantes pueden crear y dar seguimiento a solicitudes de cambios de grupo, intercambios y otras peticiones académicas.
- **Visualización del Pensum**: Interfaz interactiva que muestra el plan de estudios organizado por semestres con indicadores visuales del estado de cada curso.
- **Seguimiento de Progreso**: Sistema de métricas que permite visualizar el avance académico mediante créditos aprobados y pendientes.
- **Rol Basado en Permisos**: Diferentes funcionalidades según el rol del usuario (estudiante o docente).

## Características Principales

### Para Estudiantes
- Creación de solicitudes académicas (SWAP, cambios de grupo, etc.)
- Visualización detallada del pensum de estudios
- Seguimiento del progreso académico en tiempo real
- Panel de estadísticas personalizadas
- Gestión de solicitudes pendientes y su historial

### Para Docentes
- Revisión y aprobación/rechazo de solicitudes estudiantiles
- Acceso a estadísticas generales del sistema
- Gestión de solicitudes asignadas

### Características Técnicas
- Autenticación segura con gestión de contextos
- Validación de datos con Zod
- Animaciones Lottie para mejor experiencia de usuario
- Notificaciones toast para feedback inmediato
- Diseño responsivo con TailwindCSS
- Gráficos interactivos con Chart.js

## Stack Tecnológico

### Frontend Core
- **React 19.1.1** - Biblioteca principal para la interfaz de usuario
- **TypeScript 5.9.3** - Tipado estático para mayor seguridad en el código
- **Vite 7.1.7** - Herramienta de build y desarrollo ultra-rápida
- **React Router DOM 7.9.4** - Enrutamiento declarativo para la aplicación

### Estilizado y UI
- **TailwindCSS 4.1.14** - Framework de utilidades CSS
- **HeadlessUI 2.2.9** - Componentes UI accesibles y no estilizados
- **Lucide React 0.546.0** - Biblioteca de iconos modernos

### Funcionalidades Adicionales
- **Axios 1.12.2** - Cliente HTTP para comunicación con APIs
- **Zod 4.1.12** - Validación de esquemas de datos
- **React Toastify 11.0.5** - Sistema de notificaciones
- **Chart.js 4.5.1** + **React ChartJS-2 5.3.1** - Visualización de datos
- **Lottie React 2.4.1** - Animaciones vectoriales

### Desarrollo
- **ESLint 9.36.0** - Linting de código
- **React Compiler** - Optimización automática de componentes
- **PostCSS 8.5.6** + **Autoprefixer 10.4.21** - Procesamiento de CSS

## Estructura del Proyecto

```
src/
├── api/                 # Configuración de clientes API
├── assets/              # Recursos estáticos (animaciones, imágenes)
├── components/          # Componentes reutilizables globales
├── context/            # Contextos de React (Auth, etc.)
├── hooks/              # Custom hooks para lógica reutilizable
├── lib/                # Utilidades y helpers
│   ├── components/     # Componentes de biblioteca
│   └── interceptors/   # Interceptores de Axios
├── pages/              # Páginas principales de la aplicación
│   ├── dashboard/      # Panel principal
│   └── Pensum/         # Visualización del pensum
├── schemas/            # Esquemas de validación Zod
└── App.tsx            # Componente principal
```

## Instalación

### Prerrequisitos
- Node.js 18+ instalado
- npm o yarn como gestor de paquetes

### Pasos de Instalación

1. Clonar el repositorio:
```bash
git clone <repository-url>
cd squad-genesis-frontend-2025-2
```

2. Instalar dependencias:
```bash
npm install
```

3. Configurar variables de entorno (si es necesario):
```bash
# Crear archivo .env con las variables necesarias
```

## Scripts Disponibles

```bash
# Iniciar servidor de desarrollo
npm run dev

# Construir para producción
npm run build

# Ejecutar linting
npm run lint

# Previsualizar build de producción
npm run preview
```

## Configuración

### React Compiler
El proyecto tiene habilitado React Compiler para optimización automática de componentes. Esto puede impactar el rendimiento durante el desarrollo y el build. Para más información, consulte la [documentación oficial](https://react.dev/learn/react-compiler).

### ESLint
La configuración de ESLint puede ser expandida para incluir reglas de type-aware linting. Se recomienda habilitar estas reglas para aplicaciones en producción:

```js
// eslint.config.js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      tseslint.configs.recommendedTypeChecked,
      tseslint.configs.strictTypeChecked,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
])
```

## Despliegue

El proyecto está configurado para ser desplegado en cualquier plataforma que soporte aplicaciones estáticas (Vercel, Netlify, etc.):

1. Ejecutar `npm run build` para crear la carpeta `dist/`
2. Desplegar el contenido de `dist/` en el servidor deseado

## Licencia

Este proyecto es privado y propiedad de Genesis-SIRHA.

## Equipo de Desarrollo

Genesis-SIRHA Development Team
