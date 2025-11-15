**PRÁCTICAS DE INTERACCIÓN PERSONA-ORDENADOR I  
GRADO EN INGENIERÍA INFORMÁTICA  
2025/2026**
[EnunciadoPractica2526_TPVComida.pdf](https://github.com/user-attachments/files/23563675/EnunciadoPractica2526_TPVComida.pdf)
---

## **OBJETIVO**

Fijar los fundamentos teóricos mediante el desarrollo de un prototipo de aplicación interactiva de escritorio con interfaz gráfica de usuario (GUI (Graphical User Interface)) en WPF (Windows Presentation Foundation), teniendo en cuenta los aspectos de usabilidad y factores humanos estudiados en las sesiones de teoría de la asignatura (leyes de Gestalt, empleo de metáforas, selección adecuada de colores y layouts, etc.). Para ello, hay que poner especial atención en:  

- El diseño de ventanas y posicionamiento de controles.  
- El diseño de formularios y listados de información.  
- El diseño del lenguaje visual (iconos) y textual (mensajes de aviso, error, ayuda al usuario, etc.).  
- La entrada correcta de información por parte del usuario; proporcionando el feedback adecuado.  
- Al ser una aplicación de escritorio, se recomienda:  
  - Ajustar el tamaño de sus ventanas.  
  - Minimizar la navegación.  

---

## **ENUNCIADO Y REQUISITOS**

Se pide diseñar e implementar un **PROTOTIPO** (Recuerda que no se exige que la aplicación sea completamente funcional. Por tanto, hay que centrarse en diseñar e implementar las distintas pantallas y diálogos de los que constaría la aplicación, incluyendo algunos datos de prueba.) de aplicación de escritorio con GUI para la gestión de un establecimiento de venta de comida casera (TPV (Terminal de Punto de Venta)), con las características que se enumeran a continuación:

### **La información que se deberá gestionar es la siguiente:**

1. **Productos**, organizados en las siguientes categorías: entrantes, platos, postres y bebidas.  
   De todos ellos se mostrará una foto, junto con los ingredientes principales, su precio e información sobre alérgenos.  
   Los platos también pueden clasificarse por categorías; por ejemplo: ensaladas, huevos, arroces y pastas, asados, pescados…  

2. **Pedidos**, que podrán hacerse en el propio establecimiento o por teléfono.  
   Los clientes podrán:  
   - (a) recoger el pedido en el propio establecimiento en el mismo instante en el que realizan el pedido;  
   - (b) recoger el pedido en el establecimiento a una hora (o franja horaria) concreta, que deberán indicar al realizar el pedido;  
   - (c) recibir el pedido en su domicilio, a la hora que indiquen (lo cual supone un coste adicional dependiendo de la localidad de envío).  

   - De cada pedido se mostrará la fecha y hora de realización; si se ha hecho en el establecimiento o por teléfono; hora de recogida/recepción del pedido; dirección de entrega (en la modalidad de entrega a domicilio); identificador de cliente que lo hace (si el cliente está registrado en el sistema); productos que componen el pedido; número de unidades de cada uno; importe total del pedido y forma de pago.  
   - Los pedidos podrán tener varios estados (algunos ejemplos: en elaboración, entregado, recogido, pagado, pendiente de pago, etc.).  
   - Por cada pedido superior a 20€, el cliente obtendrá 3 puntos, que podrá acumular para futuros pedidos o canjearlos por envío gratuito a domicilio en el pedido actual.  

3. **Clientes**. De cada cliente habitual, que desee estar registrado en el sistema, se podrá acceder a su nombre y apellidos, dirección/es, teléfono/s, correo/s electrónico/s, alergias e intolerancias, forma de pago, historial de pedidos, puntos acumulados y puntos canjeados.  

La gestión consiste en realizar altas, bajas, modificaciones y consulta de la información, por lo que debe soportarse el tratamiento dinámico (altas, bajas y modificaciones) de los datos mostrados en los listados de información (listas y tablas).

Solo habrá un tipo de usuario (rol) en la aplicación, que es el de la persona que realiza la gestión; en este caso, el responsable de la gestión del contenido del TPV.

No es necesario que incluya persistencia (los datos podrían “perderse” al cerrar la aplicación). Para simular su funcionamiento, basta incluir unos pocos datos de prueba en el propio código de la aplicación o en ficheros de texto o XML (incluidos como recursos en el proyecto).

Puede haber más de una persona encargada de la gestión de la aplicación. Por eso:  

- El acceso será mediante identificación y clave (ventana de login).  
- Después de la autenticación correcta, la aplicación mostrará los datos (incluyendo foto de su perfil) de la persona que accede, así como la fecha del último acceso.  

En cualquier momento debe ser accesible:  

- La posibilidad de salir de la aplicación.  
- La ayuda.  
- La capacidad de adaptación (Adaptación a las preferencias o necesidades particulares de los usuarios. Algunos ejemplos pueden ser: cambio de tipo de fuente o de su tamaño; modificación del layout; modificación del look & feel, etc. Las capacidades de adaptación de la interfaz son opcionales y quien desee incluirlas en su prototipo deberá investigar acerca de cómo implementarlas) (opcional).  

Se incluirá un sistema de ayuda y documentación que contemple:  

- Ayuda sensible al contexto, suministrando información acerca de los elementos que componen la interfaz (uso de tooltips, etc.).  
- Ayuda y confirmación de acciones que pueden ocasionar error, pérdida o modificación de datos, mediante cuadros de diálogo.  
- Información de autoría de la aplicación (autor/es, fecha de realización, versión, etc.).  

---

## **NORMAS**

La práctica se realizará en grupos de tres personas.

---

## **EVALUACIÓN**

Los 3,5 puntos correspondientes a las prácticas de la asignatura se repartirán así:

### **1. Prototipo software final de la aplicación: 2,5 puntos**, según los siguientes criterios:

- Complejidad de la solución desarrollada.  
- Calidad y usabilidad del diseño, y organización de la interfaz: estética y selección adecuada de los iconos y metáforas, ayuda al usuario, gestión y prevención de errores, retroalimentación, flexibilidad, consistencia, estructuración y presentación de los datos, selección adecuada de layouts, modelo de navegación adecuado y flexible, etc.  
- Funcionamiento seguro y estable del prototipo.  
- Creatividad y originalidad de la solución desarrollada.  

### **2. Memoria de la práctica: 0,5 puntos**, en base a los criterios que siguen:

- Redacción, ortografía, presentación y organización de la memoria.  
- Justificación del diseño de la GUI, conectándolo con el contenido teórico de la asignatura.  
- Calidad del manual de usuario de la aplicación (vídeo demostración).  

**Participación en los dos hitos de seguimiento (voluntario): 0,5 puntos.**  
Es necesario entregar y defender ambos hitos para optar a ser calificado en este apartado.  

- **Hito 1:** Análisis de requisitos y bocetos (A lo largo del desarrollo del prototipo el diseño de ventanas y del diálogo podrá sufrir modificaciones con respecto al diseño creado en los primeros bocetos y defendido en el Hito 1) de la aplicación.  
- **Hito 2:** Primer prototipo software de la aplicación (incluyendo ventanas, formularios y toda la funcionalidad que se haya podido implementar hasta la fecha).  

---

## **ENTREGAS**

Las entregas se harán a través de las tareas definidas en cada caso en Campus Virtual y basta con que las haga un miembro del grupo. En cada tarea se subirá un único archivo .zip, nombrado con el primer apellido de cada uno de los integrantes del grupo.

### **Para el Hito 1 habrá que entregar:**

- Documento en PDF en el que se especifiquen los requisitos de la aplicación que se vaya a implementar. Se incluirá un breve estudio de aplicaciones y páginas web (entre 2 y 4 es suficiente) que sean utilizadas en el dominio de la aplicación a desarrollar o incluyan funcionalidades similares a las que hay que soportar.  
- A continuación, irán las imágenes de los bocetos de baja fidelidad creados.  
- Si los bocetos se han hecho con la aplicación Balsamiq Mockups (https://balsamiq.com/), se pueden incluir en la entrega los archivos de los bocetos generados por la aplicación (formatos xml, bmml, ...).  

### **Para el Hito 2 se entregará:**

- Primer prototipo software de la aplicación (incluyendo ventanas, formularios y toda la funcionalidad que se haya podido implementar hasta la fecha).  

### **En el caso de la entrega final, el archivo comprimido constará de:**

1. **PROTOTIPO SOFTWARE FINAL** de la aplicación, en un fichero comprimido con el proyecto desarrollado en Visual Studio. Hay que asegurarse de que:  
   - La aplicación se ejecuta correctamente en distintos equipos.  
   - Se incluye el fichero leeme.txt con:  
     - los nombres de las personas que integran el grupo;  
     - datos de autenticación (login y password) para probar su funcionamiento.  

2. **MEMORIA** de la práctica realizada en formato PDF, organizada según las siguientes secciones:  
   - Portada, con el nombre de los integrantes del grupo y su porcentaje de participación en la elaboración de la práctica.  
   - Introducción: objeto y delimitación de la práctica desarrollada.  
   - Análisis comparativo de aplicaciones y/o webs existentes en el mercado relacionadas con la temática de la práctica (entre 2 y 4 es suficiente).  
   - Análisis de requisitos. Listado final de los requisitos del software (basados en el enunciado proporcionado, pero que pueden ser adaptados, modificados y ampliados). Se valorará positivamente la inclusión del diagrama de casos de uso de la aplicación.  
   - Bocetos de la aplicación, realizados en papel (Serán escaneados e incluidos como imagen en la memoria) o con alguna herramienta de prototipado (Balsamiq Mockup o cualquier otra herramienta de características similares para la creación de bocetos de baja fidelidad).  
   - Tecnología y recursos utilizados. Aquí se pueden incluir referencias a librerías y otros recursos empleados.  
   - Justificación del diseño de la GUI en base a lo estudiado en teoría (layouts, agrupación de controles, uso de colores, selección y uso de iconos, etc.), incluyendo para ello capturas de pantalla de la interfaz de usuario final de la aplicación.  

3. **MANUAL DE USUARIO** de la aplicación en formato de video demostración en el que se muestre el funcionamiento de la aplicación desarrollada (Se puede hacer uso cualquier herramienta de grabación de la pantalla, aunque se recomienda, por su facilidad de uso, la grabación mediante MS Teams: https://support.microsoft.com/es-es/office/reproducir-y-compartir-la  
grabaci%C3%B3n-de-una-reuni%C3%B3n-en-teams-7d7e5dc5-9ae4-4b94-8589-27496037e8fa).  
   - Si el archivo “pesa” demasiado, se subirá a cualquier plataforma gratuita y en el archivo .zip se incluirá un documento de texto con el enlace al vídeo en dicha plataforma.  

---

## **FECHAS LÍMITE DE ENTREGA**

### **Convocatoria Ordinaria**

- **Hito 1**  
  - Entrega:  
    - Grupos A1 y B1: 1 de noviembre de 2025  
    - Grupos C1 y BC: 4 de noviembre de 2025  
  - Defensa: Semana del 4 al 7 de noviembre de 2025  

- **Hito 2**  
  - Entrega:  
    - Grupos A1 y B1: 5 de diciembre de 2025  
    - Grupos C1 y BC: 9 de diciembre de 2025  
  - Defensa: Semana del 9 al 12 de diciembre de 2025  

- **PRÁCTICA FINAL:** 12 de enero de 2026  

### **Convocatoria Extraordinaria**

- **PRÁCTICA FINAL:** 3 de junio de 2026  
