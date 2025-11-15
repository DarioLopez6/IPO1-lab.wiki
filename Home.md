# 🎨 **PRÁCTICAS DE INTERACCIÓN PERSONA-ORDENADOR I**  
### 🎓 **GRADO EN INGENIERÍA INFORMÁTICA — 2025/2026**

---

## 🎯 **OBJETIVO**

Fijar los fundamentos teóricos mediante el desarrollo de un prototipo de aplicación interactiva de escritorio con interfaz gráfica de usuario (GUI (Graphical User Interface )) en WPF (Windows Presentation Foundation), teniendo en cuenta los aspectos de usabilidad y factores humanos estudiados en las sesiones de teoría de la asignatura (leyes de Gestalt, empleo de metáforas, selección adecuada de colores y layouts, etc.).  

Para ello, hay que poner especial atención en:

- 🪟 El diseño de ventanas y posicionamiento de controles.  
- 📋 El diseño de formularios y listados de información.  
- 🎨 El diseño del lenguaje visual (iconos) y textual (mensajes de aviso, error, ayuda al usuario, etc.).  
- 📝 La entrada correcta de información por parte del usuario; proporcionando el feedback adecuado.  
- 💻 Al ser una aplicación de escritorio, se recomienda:  
  - Ajustar el tamaño de sus ventanas.  
  - Minimizar la navegación.  

---

## 📦 **ENUNCIADO Y REQUISITOS**

Se pide diseñar e implementar un **PROTOTIPO** (…) de aplicación de escritorio con GUI para la gestión de un establecimiento de venta de comida casera (TPV (…) ), con las características que se enumeran a continuación:

---

### 🍽️ **1. Productos**

Organizados en las siguientes categorías: entrantes, platos, postres y bebidas.  
De todos ellos se mostrará una foto, junto con los ingredientes principales, su precio e información sobre alérgenos.  
Los platos también pueden clasificarse por categorías (ensaladas, huevos, arroces y pastas, asados, pescados…).

---

### 🛒 **2. Pedidos**

Podrán hacerse en el propio establecimiento o por teléfono.  
Los clientes podrán:

- (a) recoger el pedido en el propio establecimiento en el mismo instante;  
- (b) recoger el pedido a una hora o franja horaria concreta;  
- (c) recibir el pedido en su domicilio, con coste adicional según localidad.

Se mostrará:

- Fecha y hora de realización, modalidad (establecimiento o teléfono), hora de recogida/recepción, dirección de entrega (si aplica), identificador de cliente (si está registrado), productos del pedido, unidades, importe total y forma de pago.  
- Los pedidos podrán tener varios estados (en elaboración, entregado, recogido, pagado, pendiente de pago, etc.).  
- Por cada pedido superior a 20€, el cliente obtiene 3 puntos para acumular o canjear por envío gratuito.

---

### 👤 **3. Clientes**

Para cada cliente habitual registrado se podrá acceder a:

- Nombre y apellidos  
- Direcciones  
- Teléfonos  
- Correos electrónicos  
- Alergias o intolerancias  
- Forma de pago  
- Historial de pedidos  
- Puntos acumulados y canjeados  

---

⚙️ **La gestión incluye altas, bajas, modificaciones y consulta**, con tratamiento dinámico de datos.

👤 **Un único tipo de usuario**: la persona encargada de la gestión del TPV.

💾 **No es necesaria persistencia** — los datos pueden perderse al cerrar.

🔐 Acceso mediante login y, tras autenticación correcta, se mostrará foto de perfil y último acceso.

🔍 En cualquier momento debe ser accesible:

- 🚪 Salir de la aplicación  
- ❓ Ayuda  
- 🎚️ Capacidad de adaptación (opcional)  

---

## 🆘 **Sistema de Ayuda**

Incluye:

- Ayuda sensible al contexto (tooltips)  
- Cuadros de diálogo de confirmación para operaciones importantes  
- Información de autoría  

---

## 📘 **NORMAS**

La práctica se realizará en **grupos de tres personas**.

---

## 📝 **EVALUACIÓN**

Total: **3,5 puntos**

---

### 🧪 **1. Prototipo Software Final — 2,5 puntos**

Criterios:

- Complejidad  
- Calidad y usabilidad  
- Gestión y prevención de errores  
- Retroalimentación  
- Flexibilidad, consistencia y presentación de datos  
- Navegación adecuada  
- Funcionamiento estable  
- Creatividad y originalidad  

---

### 📄 **2. Memoria de la práctica — 0,5 puntos**

Incluye:

- Redacción y presentación  
- Justificación del diseño de la GUI  
- Calidad del manual de usuario (vídeo)

---

### 🔍 **Participación en hitos — 0,5 puntos (voluntario)**

- **Hito 1:** Análisis de requisitos y bocetos  
- **Hito 2:** Primer prototipo software  

---

## 📤 **ENTREGAS**

Un único archivo `.zip` por grupo.

---

### 📌 **Hito 1**

- Documento PDF con requisitos  
- Estudio de aplicaciones y webs (2–4)  
- Bocetos de baja fidelidad  
- (Opcional) Archivos Balsamiq  

---

### 📌 **Hito 2**

- Primer prototipo software  

---

### 🏁 **Entrega Final**

#### **1. Prototipo final (Visual Studio)**  
Incluye archivo `leeme.txt` con:  
- Nombres del grupo  
- Login y password  

---

#### **2. Memoria (PDF)**  
Contiene:

- Portada con miembros y participación  
- Introducción  
- Análisis comparativo  
- Requisitos y casos de uso  
- Bocetos  
- Tecnología y recursos  
- Justificación del diseño GUI con capturas  

---

#### **3. Manual de Usuario (Vídeo)**  
Si ocupa mucho, se sube a plataforma externa y se deja enlace en el .zip.

---

## ⏰ **FECHAS LÍMITE DE ENTREGA**

### 📅 **Convocatoria Ordinaria**

**Hito 1**
- A1 y B1: 1 nov 2025  
- C1 y BC: 4 nov 2025  
- Defensa: 4–7 nov 2025  

**Hito 2**
- A1 y B1: 5 dic 2025  
- C1 y BC: 9 dic 2025  
- Defensa: 9–12 dic 2025  

**Práctica Final:** 12 ene 2026  

---

### 📅 **Convocatoria Extraordinaria**

- **Práctica Final:** 3 jun 2026  
