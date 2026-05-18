# SPEC.md

# Funcionalidad solicitada

Construir una landing page moderna para una universidad ficticia utilizando:

- HTML
- Tailwind CSS
- JavaScript básico

La landing page debe mostrar información institucional y oferta educativa de forma visual y responsive.

---

# Sistema actual

Tecnologías involucradas:

- HTML
- Tailwind CSS
- JavaScript básico

Archivos esperados:

- index.html
- styles.css
- assets/
- README.md

No existen módulos backend ni conexión a base de datos.

---

# Objetivo

Crear una landing page profesional y moderna para atraer alumnos potenciales y mostrar la oferta educativa de la universidad ficticia.

El sitio debe ser responsive, visualmente atractivo y estar listo para desplegarse como sitio estático.

---

# Alcance

La solución debe incluir:

- Navbar responsive
- Hero principal
- Sección de oferta educativa
- Sección de beneficios
- Testimonios ficticios
- Formulario visual de contacto
- Footer
- Diseño responsive
- SEO básico
- Código limpio y organizado

Oferta educativa incluida:

- Ingeniería en Sistemas
- Ciberseguridad
- Marketing Digital
- Diseño Multimedia

---

# Fuera de alcance

No debe incluir:

- Backend
- Base de datos
- Autenticación
- Panel administrativo
- APIs externas
- Formularios funcionales
- Frameworks como React o Vue
- Librerías innecesarias

---

# Reglas de negocio

- El diseño debe ser moderno y profesional.
- El sitio debe seguir enfoque mobile first.
- La navegación debe funcionar correctamente en móvil y escritorio.
- El formulario de contacto será únicamente visual.
- La oferta educativa debe mostrarse mediante tarjetas visuales.
- Debe mantenerse consistencia visual en colores, espaciados y tipografía.
- El código debe ser fácil de mantener y entender.

---

# Modelo de datos

No existe base de datos.

Datos ficticios utilizados directamente en el frontend:

## Carreras

- Ingeniería en Sistemas
- Ciberseguridad
- Marketing Digital
- Diseño Multimedia

## Beneficios

- Docentes certificados
- Laboratorios modernos
- Modalidad flexible
- Bolsa de trabajo

## Testimonios

Al menos 3 testimonios ficticios de estudiantes.

---

# Flujo funcional

## Flujo del usuario

1. El usuario entra a la landing page.
2. Visualiza información principal en el hero.
3. Navega por la oferta educativa.
4. Consulta beneficios institucionales.
5. Lee testimonios.
6. Completa formulario visual de contacto.

## Flujo del sistema

1. Renderizar landing page responsive.
2. Mostrar correctamente todas las secciones.
3. Adaptar contenido según tamaño de pantalla.

---

# Validaciones

## Frontend

- Navbar responsive funcional.
- Diseño adaptable a móvil, tablet y escritorio.
- Inputs del formulario con estilos correctos.
- Botones accesibles y visibles.
- No debe existir desbordamiento horizontal.

## Backend

No aplica.

---

# Seguridad

- No almacenar datos.
- No manejar autenticación.
- No usar información sensible.
- Evitar scripts inseguros o dependencias innecesarias.

---

# Criterios de aceptación

La funcionalidad se considera terminada cuando:

- Todas las secciones requeridas estén implementadas.
- El sitio sea completamente responsive.
- El diseño sea moderno y consistente.
- El proyecto funcione como sitio estático.
- Tailwind CSS esté correctamente configurado.
- El código esté organizado y limpio.
- Exista README.md explicando el proyecto.

---

# Pruebas recomendadas

- Validar responsive en:
  - móvil
  - tablet
  - escritorio

- Verificar:
  - navegación visual
  - espaciados
  - accesibilidad básica
  - visualización correcta de tarjetas
  - funcionamiento visual del formulario
  - carga correcta de estilos Tailwind
  - estructura semántica HTML