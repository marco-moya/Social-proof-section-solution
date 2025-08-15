# Frontend Mentor - Social proof section solution

Este proyecto es una solución al reto [Social proof section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-proof-section-6e0qTv_bA). El objetivo es crear una sección de prueba social responsiva que muestre reseñas y testimonios de usuarios, siguiendo el diseño propuesto.

## Tabla de contenidos
- [Resumen](#resumen)
  - [El reto](#el-reto)
  - [Captura de pantalla](#captura-de-pantalla)
  - [Enlaces](#enlaces)
- [Mi proceso](#mi-proceso)
  - [Tecnologías utilizadas](#tecnologías-utilizadas)
  - [Lo que aprendí](#lo-que-aprendí)
  - [Desarrollo futuro](#desarrollo-futuro)
  - [Recursos útiles](#recursos-útiles)
- [Autor](#autor)
- [Agradecimientos](#agradecimientos)

## Resumen

### El reto

Los usuarios deben poder:
- Ver el layout óptimo para la sección según el tamaño de pantalla de su dispositivo.
- Visualizar las reseñas y testimonios de clientes de manera clara y atractiva.

### Captura de pantalla

![Vista del proyecto](./design/solution.png)

### Enlaces

- Solución: [GitHub](https://github.com/marco-moya/Social-proof-section-solution)
- Sitio en vivo: [GitHub Page](https://marco-moya.github.io/Social-proof-section-solution)

## Mi proceso

### Tecnologías utilizadas
- HTML5 semántico
- SCSS usando metodología BEM
- Flexbox y CSS Grid
- Mobile-first workflow
- Fuentes personalizadas (League Spartan)

### Lo que aprendí
- Cómo estructurar el HTML usando BEM para facilitar el mantenimiento y la escalabilidad del CSS.
- Uso de SCSS para crear mixins reutilizables y variables de color.
- Implementación de layouts responsivos con Grid y Flexbox.
- Optimización de la experiencia visual en dispositivos móviles y escritorio.

Ejemplo de estructura BEM:
```html
<article class="social-proof">
  <section class="social-proof__header">...</section>
</article>
```

Ejemplo de mixin SCSS:
```scss
@mixin content-direction($direction: row) {
  display: flex;
  flex-direction: $direction;
}
```

### Desarrollo futuro
- Mejorar la accesibilidad (etiquetas ARIA, contraste de colores, navegación por teclado).
- Agregar animaciones sutiles para mejorar la experiencia de usuario.
- Implementar pruebas automatizadas para asegurar la calidad visual en diferentes dispositivos.

### Recursos útiles
- [Guía BEM](http://getbem.com/introduction/)
- [Documentación oficial de SCSS](https://sass-lang.com/guide)
- [Guía de CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Frontend Mentor](https://www.frontendmentor.io/resources)

## Autor
- Nombre: Marco Moya
- Frontend Mentor: [@marco-moya](https://www.frontendmentor.io/profile/marco-moya)

## Agradecimientos
Gracias a la comunidad de Frontend Mentor por los recursos y feedback. Inspiración visual tomada del diseño original del reto.
