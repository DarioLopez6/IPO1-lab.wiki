# Guía de Diseño y Estilos del Proyecto

Para mantener una interfaz clara, coherente y visualmente agradable, se establecen las siguientes bases de diseño para cada tipo de elemento UI. Estos estilos deben respetarse como guía general, pudiendo ampliarse o mejorarse según el código ya existente.

---

## 🎚️ RadioButtons
- **Estado normal**:
  - Fondo **gris**.
  - Texto **negro**.
- **Estado pulsado**:
  - Fondo **naranja**.
  - Texto **blanco**.
- **Forma**:
  - **Bordes redondeados** siempre.
- Para estilos más avanzados, consultar el **código ya implementado** o realizar investigación adicional.

---

## 🔘 Botón Normal
- Estilo base que genera Visual Studio por defecto.
- **Fondo gris**, **texto negro**, **sin bordes visibles**.
- **Bordes redondeados** obligatorios (aunque Visual Studio no los ponga por defecto).
- Para mejoras de diseño, revisar implementaciones previas o investigar plantillas WPF.

---

## ⭐ Botón Especial
- Misma base que el botón normal, pero:
  - **Color naranja** de fondo.
  - **Texto blanco**.
- Se usa para acciones importantes o principales.

---

## ℹ️ Botón de Información
- Similar al botón normal, pero con:
  - **Borde de color gris claro**, ligeramente más oscuro que el fondo normal.
  - Inspirarse en el botón de **ayuda ya implementado** para mantener consistencia.

---

## 🟦 Borders
- Color **gris claro**.
- **Esquinas redondeadas**.
- Utilizar para separar zonas, agrupar elementos o destacar secciones.

---

## 📝 Títulos y Subtítulos
- Texto **negro**.
- Siempre con formato **Bold (negrita)**.
- Mantener una jerarquía visual clara entre título y subtítulo.

---

## 🎨 Iconografía y elementos visuales
- Se permite **libre diseño en iconos**, siempre que:
  - Respeten la estética general **blanco/naranja**.
  - Encajen correctamente dentro del contenedor donde se utilicen.
- Ante dudas, revisar el código ya hecho para mantener coherencia.

---

## ❓ Dudas y comunicación
- Cualquier duda de diseño o implementación debe consultarse por el **grupo**.
- Siempre que haya incertidumbre, revisar primero el **código ya implementado** para reutilizar estilos o seguir la misma línea visual.

---
