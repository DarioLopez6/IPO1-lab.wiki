# **PRÁCTICAS DE INTERACCIÓN PERSONA-ORDENADOR I**  
### **Grado en Ingeniería Informática — Curso 2025/2026**

---

## **OBJETIVO**

Fijar los fundamentos teóricos mediante el desarrollo de un **prototipo de aplicación interactiva de escritorio** con **interfaz gráfica de usuario (GUI)** en **WPF (Windows Presentation Foundation)**, teniendo en cuenta los aspectos de **usabilidad** y **factores humanos** estudiados en la asignatura (leyes de Gestalt, metáforas, colores, layouts, etc.).

Se debe prestar atención a:

- Diseño de ventanas y posicionamiento de controles.  
- Diseño de formularios y listados de información.  
- Diseño del lenguaje visual (iconos) y textual (mensajes de aviso, error y ayuda).  
- Entrada correcta de información por parte del usuario, proporcionando el feedback adecuado.  

Recomendaciones para aplicación de escritorio:

- Ajustar el tamaño de las ventanas.  
- Minimizar la navegación.

---

## **ENUNCIADO Y REQUISITOS**

Se pide diseñar e implementar un **prototipo** (no funcional al 100%) de una aplicación de escritorio tipo **TPV** para la gestión de un establecimiento de venta de comida casera.

### **Información a gestionar**

1. **Productos**, organizados en categorías: entrantes, platos, postres y bebidas.  
   - Cada producto mostrará: foto, ingredientes principales, precio e información de alérgenos.  
   - Los platos podrán clasificarse además por categorías (ensaladas, huevos, arroces, pastas, asados, pescados…).

2. **Pedidos**, que pueden realizarse en el establecimiento o por teléfono.  
   Los clientes podrán:
   - (a) Recoger el pedido en el momento.  
   - (b) Recogerlo a una hora/franja concreta.  
   - (c) Recibirlo a domicilio (con coste según localidad).

   De cada pedido se mostrará:  
   - Fecha y hora de realización.  
   - Si se hizo en el establecimiento o por teléfono.  
   - Hora de recogida/recepción.  
   - Dirección de entrega (si aplica).  
   - Cliente (si está registrado).  
   - Productos y cantidades.  
   - Importe total y forma de pago.  
   - Estado del pedido (en elaboración, entregado, recogido, pagado, pendiente de pago, etc.).  

   **Puntos:**  
   - Si el pedido supera 20€, el cliente obtiene **3 puntos**.  
   - Los puntos pueden acumularse o canjearse por **envío gratuito**.

3. **Clientes** (habituales registrados):  
   - Nombre, apellidos, direcciones, teléfonos, correos electrónicos.  
   - Alergias/intolerancias.  
   - Forma de pago.  
   - Historial de pedidos.  
   - Puntos acumulados/canjeados.

La gestión debe permitir altas, bajas, modificaciones y consultas. Los datos del listado deben ser dinámicos.

Solo hay un tipo de usuario: **responsable de gestión del TPV**.

**No es necesaria persistencia**: basta con datos de prueba en código, TXT o XML.

### **Acceso a la aplicación**

- Ventana de login con identificación y clave.  
- Tras autenticación, debe mostrarse:  
  - Datos del responsable (incluida foto de perfil).  
  - Fecha del último acceso.

### **Accesible en cualquier momento**

- Salir de la aplicación.  
- Ayuda.  
- Adaptación de la interfaz (opcional): cambio de fuente, tamaño, layout, look & feel…

### **Sistema de ayuda**

- Ayuda sensible al contexto (tooltips).  
- Cuadros de diálogo para acciones peligrosas (pérdida de datos, etc.).  
- Información de autoría (autor/es, fecha, versión).

---

## **NORMAS**

Las prácticas se realizan en **grupos de tres personas**.

---

## **EVALUACIÓN**

### **1. Prototipo software final (2,5 puntos)**  
Criterios:

- Complejidad de la solución.  
- Calidad y usabilidad del diseño.  
- Selección de iconos, metáforas, retroalimentación, consistencia, layouts, navegación…  
- Estabilidad y seguridad del prototipo.  
- Creatividad y originalidad.

### **2. Memoria de la práctica (0,5 puntos)**

Se valora:

- Redacción, ortografía y presentación.  
- Justificación del diseño de la GUI según teoría.  
- Calidad del manual (vídeo demostración).

### **3. Participación en los hitos (0,5 puntos)**

Para puntuar, hay que entregar y defender ambos:

#### **Hito 1**
- Análisis de requisitos y bocetos (que pueden cambiar en el desarrollo).

#### **Hito 2**
- Primer prototipo software (ventanas, formularios, funcionalidad disponible).

---

## **ENTREGAS**

Las entregas se hacen en Campus Virtual. Un único .zip por grupo.

### **Hito 1 — Debe incluir:**

- PDF con requisitos.  
- Estudio breve de 2–4 aplicaciones similares.  
- Bocetos de baja fidelidad.  
- Si se usa Balsamiq: incluir archivos XML/BMML.

### **Hito 2 — Debe incluir:**

- Primer prototipo funcional (Visual Studio).

### **Entrega final — Contenido del .zip**

#### **1. Prototipo final**  
Incluye el proyecto completo de Visual Studio:  
- Debe ejecutarse en varios equipos.  
- Archivo **leeme.txt** con:  
  - Nombres del grupo.  
  - Datos de autenticación (login/password de prueba).

#### **2. Memoria (PDF)**  
Secciones:

- Portada (nombres y porcentaje de participación).  
- Introducción.  
- Análisis comparativo de aplicaciones (2–4).  
- Análisis de requisitos + casos de uso.  
- Bocetos (escaneados o hechos con herramienta).  
- Tecnología y recursos usados.  
- Justificación del diseño de GUI (capturas incluidas).

#### **3. Manual de usuario (vídeo)**  
- Demostración del funcionamiento.  
- Si pesa demasiado: subirlo a una plataforma y entregar enlace en un TXT.

---

## **FECHAS LÍMITE**

### **Convocatoria Ordinaria**

**Hito 1 — Entrega**  
- Grupos A1 y B1: **1 noviembre 2025**  
- Grupos C1 y BC: **4 noviembre 2025**  
**Defensa:** Semana del 4–7 noviembre 2025

**Hito 2 — Entrega**  
- Grupos A1 y B1: **5 diciembre 2025**  
- Grupos C1 y BC: **9 diciembre 2025**  
**Defensa:** Semana del 9–12 diciembre 2025

**Práctica final:** **12 enero 2026**

### **Convocatoria Extraordinaria**

- **Práctica final:** **3 junio 2026**

---
