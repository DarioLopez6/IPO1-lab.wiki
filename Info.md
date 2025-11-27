# Guía Básica de Configuración y Estilo del Proyecto

## Cómo programar
1. **Clonar o descargar el repositorio.**
2. **Abrir el proyecto en Visual Studio.**
3. **Verificar que todo se haya cargado correctamente.**
4. **Abrir la solución WPF** haciendo doble clic en el archivo `.sln`.

---

## Recomendaciones de uso de contenedores WPF
- **Grid**: Para crear *cuadrículas sostenibles* y organizar la interfaz.
- **Border**: Para *segmentos separados* o resaltar áreas.
- **StackPanel**: Para *apilar elementos* vertical u horizontalmente.
- **DockPanel**: Para crear un *panel simple* con elementos anclados.

---

## [Diseño visual](./Diseño)
- **Colores**:  
  - Usar tonos **blancos**, **naranjas** y **colores muy claros**.
- **Botones**:  
  - En general **grises**, con **esquinas redondeadas**.  
  - **Naranja** para acciones importantes.

---

## Control de versiones y buenas prácticas

### ⚠️ Cuidado con los commits
- Evitar subir **archivos temporales** que genera Visual Studio (bin, obj, .vs, etc.).
- Revisar siempre los cambios antes de hacer commit.
- Hacer commits claros, descriptivos y evitando mezclar temas no relacionados.

### Uso de IA
- Se permite usar IA **siempre que se entienda el código generado**.  
  No se aceptarán aportes que no se comprendan o no se puedan mantener.

---

## Ramificación (Workflow acordado)

### Crear ramas
- Cada vez que vayas a programar, **crear una rama nueva** desde `dev`.
- Solo se puede hacer merge a `dev` si **todo funciona correctamente**.  
  Si hay errores → **NO mergear**.
- Una vez mergeado a `dev`, la rama puede **eliminarse**.

### Roles de las ramas
- **main**: No se toca por ahora.  
- **dev**: Rama donde se integran todos los cambios funcionales.

---

## Organización y turnos al programar
- Si vas a programar, **créate un issue** para indicar que estás trabajando en ello.  
  Esto ayuda a evitar solapamiento y a mantener informados a los demás.
- Notificar si es necesario que otros lo sepan.
- Cuando termines tu turno de programación, **cierra el issue**.

---

Siguiendo estas pautas, mantendremos un proyecto organizado, limpio y consistente tanto a nivel técnico como visual.
