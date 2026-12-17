# UI Kit - Sistema de Gestión

## 1. Descripción del proyecto

Este proyecto consiste en el diseño y desarrollo de una biblioteca de componentes de interfaz de usuario (UI Kit), utilizando HTML5 y CSS3 puro.

Su finalidad es crear componentes reutilizables que permitan mantener una identidad visual consistente, accesible y adaptable para un sistema de gestión.

El proyecto utiliza una paleta de colores morados, azules y celestes, acompañada de una tipografía legible, bordes redondeados y sombras suaves.

## 2. Objetivos

- Crear componentes de interfaz reutilizables.
- Establecer una identidad visual mediante variables CSS.
- Aplicar el modelo de cajas de CSS3.
- Utilizar selectores avanzados y pseudoclases.
- Diseñar formularios accesibles.
- Implementar tarjetas, botones y etiquetas.
- Adaptar la interfaz a diferentes tamaños de pantalla.

## 3. Tecnologías utilizadas

- HTML5: estructura y contenido de la interfaz.
- CSS3: diseño visual y estilos de los componentes.
- Git: control de versiones.
- GitHub: alojamiento del repositorio remoto.
- Visual Studio Code: editor de código.

No se utilizan frameworks ni bibliotecas externas.

## 4. Estructura del proyecto

```text
UI-KIT/
│
├── index.html
├── style.css
└── README.md
```

### Descripción de los archivos

- **index.html:** contiene la estructura y demostración de los componentes.
- **style.css:** contiene las variables, estilos, selectores y reglas responsive.
- **README.md:** contiene la documentación y guía de uso.

## 5. Componentes desarrollados

### 5.1. Variables del Design System

Se utilizan variables CSS mediante `:root` para definir:

- Color primario.
- Color secundario.
- Color de éxito.
- Color de error.
- Color de advertencia.
- Tipografía principal.
- Bordes redondeados.
- Sombras.
- Transiciones.

Ejemplo:

```css
:root {
    --color-primary: #798FD8;
    --color-secondary: #00C2FF;
    --color-success: #00B894;
    --color-error: #FF4757;
    --color-warning: #FFB020;
}
```

### 5.2. Botones

Se desarrollaron tres variantes:

- `.btn-primary`: botón principal.
- `.btn-secondary`: botón secundario.
- `.btn-danger`: botón de peligro.

Ejemplo de uso:

```html
<button class="btn btn-primary">
    Guardar
</button>

<button class="btn btn-secondary">
    Cancelar
</button>

<button class="btn btn-danger">
    Eliminar
</button>
```

### 5.3. Formularios

Se desarrollaron estilos reutilizables para:

- Campos de texto.
- Campos de correo electrónico.
- Listas desplegables.
- Áreas de texto.

Se utilizan las pseudoclases `:focus` y `:required` para mejorar la interacción visual.

Ejemplo:

```html
<label for="nombre">Nombre:</label>

<input
    type="text"
    id="nombre"
    placeholder="Ingrese su nombre"
    required>
```

### 5.4. Tarjetas (Cards)

Las tarjetas permiten presentar información mediante contenedores reutilizables.

Clase principal:

```html
<article class="card">
    <h3>Casos registrados</h3>
    <p class="card-number">125</p>
    <p>Total de casos del sistema.</p>
</article>
```

Se aplican las propiedades:

- `box-shadow`.
- `border-radius`.
- `transition`.
- `transform`.

### 5.5. Badges de prioridad

Se desarrollaron tres etiquetas:

| Clase | Prioridad | Color |
|---|---|---|
| `.badge-alta` | Alta | Rojo |
| `.badge-media` | Media | Amarillo |
| `.badge-baja` | Baja | Verde |

Ejemplo:

```html
<span class="badge badge-alta">Alta</span>
<span class="badge badge-media">Media</span>
<span class="badge badge-baja">Baja</span>
```

### 5.6. Alertas

Se desarrollaron tres tipos de notificaciones:

- `.alert-success`: mensajes de éxito.
- `.alert-error`: mensajes de error.
- `.alert-warning`: mensajes de advertencia.

## 6. Características de CSS3 aplicadas

El proyecto implementa las siguientes características:

| Característica | Aplicación |
|---|---|
| Variables CSS | Definición de colores y estilos |
| Box-sizing | Modelo de cajas border-box |
| Flexbox | Distribución de elementos |
| CSS Grid | Organización de tarjetas y formularios |
| Box-shadow | Sombras de componentes |
| Border-radius | Bordes redondeados |
| :hover | Interacción al pasar el cursor |
| :focus | Efectos de enfoque |
| :focus-visible | Accesibilidad mediante teclado |
| :nth-child() | Selectores avanzados |
| ::selection | Personalización de selección |
| Media Queries | Diseño adaptable |
| prefers-reduced-motion | Accesibilidad y movimiento reducido |

## 7. Diseño responsive

Se utilizaron consultas de medios (`@media`) para adaptar la interfaz a diferentes dispositivos.

- Computadoras: distribución de varias columnas.
- Tabletas: reorganización de tarjetas y navegación.
- Celulares: distribución de una columna y botones adaptables.

## 8. Accesibilidad

Se aplicaron buenas prácticas de accesibilidad:

- Uso de etiquetas HTML semánticas.
- Textos descriptivos en los campos.
- Asociación de etiquetas mediante `for` e `id`.
- Indicadores visuales de enfoque.
- Navegación mediante teclado.
- Contraste de colores.
- Soporte para usuarios que prefieren movimiento reducido.

## 9. Instalación y ejecución

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Verificar que `index.html` y `style.css` estén en la misma carpeta.
4. Abrir el archivo `index.html` en un navegador.
5. Comprobar el funcionamiento visual de los componentes.

## 10. Control de versiones con Git

El desarrollo se realiza utilizando la rama:

`feature/ui-kit`

Comandos utilizados:

```bash
git init

git checkout -b develop

git checkout -b feature/ui-kit

git add index.html style.css README.md

git commit -m "feat: crear biblioteca de componentes UI Kit"

git push -u origin feature/ui-kit
```

### Fusión hacia develop

Una vez finalizado el desarrollo:

```bash
git checkout develop

git merge feature/ui-kit

git push origin develop
```

## 11. Resultado esperado

Al finalizar, se obtiene una biblioteca de componentes reutilizables para un sistema de gestión, con una identidad visual uniforme, adaptable y accesible.

El proyecto demuestra la aplicación práctica de HTML5, CSS3, variables, selectores avanzados, pseudoclases, modelo de cajas y diseño responsive.

---

**Proyecto académico:** Desarrollo de Sistemas Informáticos.

**Nombre:** UI Kit - Sistema de Gestión.

**Tecnologías:** HTML5, CSS3, Git y GitHub.
