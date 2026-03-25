# Lumea

Sitio web de eventos de cena cinematográfica con temática francesa. Permite explorar eventos temáticos basados en películas icónicas, unirse a una lista de acceso prioritario y acceder con una cuenta de usuario.

## Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| React | 19 | UI / componentes |
| TypeScript | 5.9 | Tipado estático |
| Vite | 8 | Bundler / servidor de desarrollo |
| TailwindCSS | v4 | Estilos utilitarios |

**Fuentes**: Playfair Display (títulos) + Raleway (cuerpo) — cargadas desde Google Fonts en `index.html`.

---

## Estructura del proyecto

```
lumea/
├── index.html                  # Punto de entrada HTML — carga fuentes
├── vite.config.ts              # Configuración de Vite
├── tsconfig.json               # Configuración TypeScript
│
└── src/
    ├── main.tsx                # Monta la app en el DOM
    ├── App.tsx                 # Raíz de la app: estado global + composición de secciones
    ├── index.css               # Variables de tema (@theme), animaciones, estilos globales
    │
    ├── data/
    │   └── events.ts           # Datos e interfaz de los 6 eventos cinematográficos
    │
    ├── components/             # Componentes reutilizables
    │   ├── Navbar.tsx          # Barra de navegación fija con links y botón "Ingresar"
    │   ├── EventCard.tsx       # Tarjeta de evento con imagen, hover y badges
    │   └── Eyebrow.tsx         # Etiqueta decorativa con líneas doradas
    │
    ├── sections/               # Secciones de la página principal (en orden de aparición)
    │   ├── HeroSection.tsx     # Hero con título multilingüe rotativo + barra de estadísticas
    │   ├── EventsSection.tsx   # Grid de los 6 eventos cinematográficos
    │   ├── ExperienceSection.tsx # Proceso de 4 pasos (I–IV)
    │   ├── AboutSection.tsx    # Historia de Lumea con collage de fotos
    │   ├── NewsletterSection.tsx # Formulario de acceso prioritario
    │   └── FooterSection.tsx   # Mapa de Google Maps + links + copyright
    │
    └── pages/
        └── AuthPage.tsx        # Página de login / registro de usuario
```

---

## Cómo funciona

### Navegación entre páginas

No se usa ninguna librería de routing. El componente `App.tsx` maneja un estado simple:

```tsx
const [page, setPage] = useState<'home' | 'auth'>('home')
```

- Cuando `page === 'home'` → se renderiza la landing page completa.
- Cuando `page === 'auth'` → se renderiza `AuthPage` a pantalla completa.

Los disparadores para ir a la pantalla de auth son:
- Botón **"Ingresar"** en el Navbar → `onLogin={() => setPage('auth')}`
- Formulario **"Unirme a la lista"** en NewsletterSection → `onJoin={() => setPage('auth')}`
- Botón **"Volver"** en AuthPage → `onBack={() => setPage('home')}`

---

### Scroll por secciones

`App.tsx` implementa un efecto de scroll anclado por sección usando el evento `wheel`. Detecta la dirección del scroll y navega a la sección anterior o siguiente según el `offsetTop` de cada sección.

Los IDs de sección en orden son:

```ts
['hero', 'eventos', 'experiencia', 'nosotros', 'newsletter-sec', 'contacto']
```

---

### Datos de eventos

Todos los eventos están centralizados en `src/data/events.ts`. Cada evento implementa la interfaz `Event`:

```ts
interface Event {
  id: number
  title: string        // Nombre de la película
  subtitle: string     // Descripción corta
  date: string
  time: string
  price: number
  genre: string
  rgb: string          // Color temático para el hover de la tarjeta
  image: string        // URL de Unsplash
  description: string
  seats: number
  soldOut: boolean
}
```

Para agregar, editar o eliminar eventos, solo hay que modificar el array `events` en ese archivo.

---

### Sistema de autenticación (UI)

`AuthPage.tsx` es una interfaz visual de autenticación (sin backend conectado). Incluye:

- Dos modos: **Iniciar sesión** y **Crear cuenta** (tabs)
- Estado de éxito con checkmark al enviar el formulario
- Campo de nombre que aparece solo en modo registro

Para conectar a un backend real (Firebase, Supabase, etc.), los `onSubmit` de cada formulario son el punto de integración.

---

### Paleta de colores

Definida en `src/index.css` con la directiva `@theme` de TailwindCSS v4:

| Variable | Valor | Uso |
|---|---|---|
| `--color-deep` | `#09090f` | Fondo principal (negro profundo) |
| `--color-canvas` | `#0d0d18` | Fondo de tarjetas y secciones |
| `--color-gold` | `#c8a96e` | Acentos dorados |
| `--color-ivory` | `#f0ead8` | Texto principal |

---

## Comandos

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

