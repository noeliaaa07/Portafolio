# Noelia Landaburu — Portafolio

Portafolio editorial de Noelia Landaburu, estudiante de cuarto año de Diseño de Moda en la Universidad Diego Portales, Santiago de Chile. Una revista visual para conocer su trabajo en moda, styling, dirección de arte y experimentación visual.

**Demo:** [Añade aquí la URL pública de GitHub Pages]  
**Video o GIF:** [Añade aquí un video/GIF mostrando la portada y al menos una ficha de proyecto]

## El proyecto

La portada presenta a Noelia Landaburu, su trabajo y accesos a proyectos, biografía y contacto. Cada tarjeta muestra una imagen, el nombre y la descripción disponible, y enlaza directamente a su ficha individual en la misma pestaña. El diseño toma como referencia revistas editoriales japonesas, zines y cultura visual Y2K: tipografía de gran formato, collage fotográfico, etiquetas técnicas, rosa neón, verde ácido y textura de papel.

## Cómo probarlo

No necesitas instalar dependencias ni compilar el proyecto:

1. Descarga o clona este repositorio.
2. Abre `docs/index.html` en un navegador.
3. Selecciona una tarjeta en «Proyectos» para abrir su ficha completa en la misma pestaña.
4. Prueba el menú y las galerías en una pantalla estrecha. Configura el correo en el atributo `data-email` de `docs/index.html` para habilitar la copia al portapapeles.

La web se publica desde la carpeta `docs/` con GitHub Pages y GitHub Actions. El workflow `.github/workflows/pages.yml` despliega al hacer push a `main` o al ejecutarlo manualmente. Para activarlo, elige **GitHub Actions** como origen de GitHub Pages.

## Tecnologías y conceptos

El proyecto usa tecnologías web nativas, sin framework ni proceso de build:

- **HTML** define la estructura semántica y los enlaces entre la portada y las fichas.
- **CSS** controla la composición editorial, la tipografía, el color y los diseños responsive.
- **JavaScript** abre el menú móvil, revela elementos al desplazarse, genera las galerías y permite copiar el correo cuando esté configurado.
- **GitHub Pages y GitHub Actions** publican automáticamente el sitio estático.

Fragmentos del código del proyecto:

```html
<a href="proyectos/darwinii.html">Darwinii</a>
```

```css
@media (max-width: 760px) {
  .project-list { grid-template-columns: 1fr; }
}
```

```js
menuToggle.addEventListener("click", () => {
  const isOpen = menuToggle.getAttribute("aria-expanded") === "true";
  menuToggle.setAttribute("aria-expanded", String(!isOpen));
  siteNav.classList.toggle("is-open", !isOpen);
});
```

**Por qué se eligieron:** HTML, CSS y JavaScript nativos bastan para un portafolio estático, hacen que cada página sea fácil de editar y se publican directamente en GitHub Pages. La rúbrica pide describir estos conceptos y permite explicar otras tecnologías si se usan; no exige React ni otro lenguaje. Migrar a un framework añadiría complejidad y un proceso de compilación sin aportar una necesidad para este sitio.

Las tarjetas de la portada enlazan directamente a cada ficha, que se abre en la misma pestaña. Las páginas separadas se conservan para cumplir el requisito de una subpágina por proyecto.

## Proyectos

Cada ficha incluye el nombre, la descripción y las imágenes del proyecto. Los proyectos digitales pueden enlazar directamente a su experiencia externa; las fichas se abren en la misma pestaña.

**Proyectos del curso:** Gestos (E01), Dos realidades (E02), Escuchar la imagen (E03 y T06) y Tocar la imagen (E04).  
**Otros proyectos:** Darwinii, Fricción, Gold Saturción, Iraca, P-V9, Starstruck y una selección de styling, dirección de arte y makeup.

Las imágenes de los proyectos están optimizadas en `docs/assets/proyectos/`. Los textos, las fichas y los enlaces se pueden editar en `docs/index.html`, `docs/proyectos/` y `docs/script.js`.

## Organización

```text
docs/
├── index.html
├── styles.css
├── script.js
├── assets/
│   └── proyectos/
└── proyectos/
```

## Créditos y licencias

- **Componente Button:** adaptación en HTML/CSS del componente Button de Wensity Labs, publicado en [21st.dev](https://21st.dev/@wensity/components/button) bajo licencia MIT. La adaptación usa variantes primaria y outline, foco accesible y movimiento de flecha; conserva el proyecto sin React, Tailwind ni dependencias externas. La atribución también aparece en el footer del sitio.
- **Imágenes:** fotografías entregadas en las carpetas de proyectos de Noelia Landaburu. Confirma la autoría, los créditos de colaboradores y los permisos de publicación antes de hacer público el sitio.
- **Tipografías:** [Anton](https://fonts.google.com/specimen/Anton), [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) y [Space Mono](https://fonts.google.com/specimen/Space+Mono), servidas por Google Fonts. Se declaran fuentes de reserva del sistema; las familias externas requieren conexión a internet.
- **Referencias visuales:** imágenes de inspiración compartidas para guiar el diseño editorial. Se usan como referencia y no se incorporan como contenido del sitio.
- **Audio y video:** no se han añadido recursos audiovisuales. Acredita autor, fuente y licencia si los incorporas.

## Reflexión del semestre — escribir personalmente

> **Esta parte la redactas tú, con tus propias palabras y sin usar IA.** Incluye tus principales aprendizajes, los desafíos que enfrentaste y cómo los resolviste; los créditos de código, componentes, tipografías, imágenes y sonidos de terceros (autor, fuente y licencia); y cómo usaste IA durante el semestre. No publiques esta nota como reflexión final: reemplázala con tu texto personal.

## Antes de publicar

- [ ] Completar la frase personal del hero y confirmar los datos de trayectoria y herramientas.
- [ ] Revisar las descripciones y confirmar el rol de Noelia y sus colaboradores en cada proyecto.
- [ ] Confirmar que el correo y los enlaces sociales estén actualizados.
- [ ] Confirmar permisos y créditos de todas las imágenes y componentes.
- [ ] Revisar el menú, las fichas y las galerías en teléfono.
- [ ] Completar la reflexión personal.
- [ ] Publicar el repositorio y habilitar GitHub Pages con GitHub Actions.
