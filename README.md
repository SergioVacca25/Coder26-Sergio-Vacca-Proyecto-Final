Se decide utilizar ***Telegram*** en reemplazo de ***WhatsApp Business***, por las siguientes cuatro consideraciones:



1. **Demora en las habilitaciones** para tener **WhatsApp Business**, al 100% funcional.
2. **Se continuar con la línea desarrollada en las Pre-Entregas** sobre la **base de las herramientas brindadas en las Clases de la Cursada**.
3. **Necesidades de alineamiento de nomenclaturas** en el proceso de habilitaciones y **aprobaciones con otras aplicaciones**, que interactúan con ***WhatsApp Business***.
4. **Costos potenciales temporales** que puede demandar el proceso de set up, teniendo en cuenta **una cursada planteada desde el aspecto educativo**, evitando costos, tal vez no necesarios para el aprendizaje en esta etapa.



\-------------------------------------------------------------------------------------------------------------------------------------------



### ***Sección 1. Caso de negocio con ROI justificado***



Se desarrolla un **proceso de automatización manual de Control y Gestión de gastos** a traves del registro de tickets y recibos, con ingreso de datos a traves de una **webchat** o **aplicación** en un **dispositivo celular**, como ***Telegram*** y un **AI Agente** que realiza tareas como ingreso de líneas en un **Google Excel Sheet, Conversion de monedas a valores en Pesos ($) y resúmenes Diarios, Semanales o Mensuales,** según el requerimiento, desde cualquier lugar, entre otras cosas.



Es un proyecto, que esta **(100% funcional, en su Inicio como Proyecto Base)**, pero que tiene gran **potencial para ser escalado,** con innumerables tareas adicionales, potenciales de ser adicionadas.



###### **Cuantificación del ROI**



1. **Si solo se considera un entorno personal**, con un promedio de **60 tickets/recibos por mes y tomando 5 minutos de procesamiento por cada uno**, demoraría **5 horas haciendo todo el proceso de consolidación el mismo día únicamente al mes (Con un equivalente de 0.0069 horas a la semana)**.

Pasar de **2 o 3 minutos por ticket, a 5 minutos por ticket**, involucra un procedimiento que **antes no tenia Actividad** o **Acción, que es la posibilidad de tener reportes parciales y en tiempo real (considerando valores estimados)**.



2\. Vamos a tomar el **costo de inversion como 12 horas (para un desarrollador ya especializado)**.



3\. Tenemos un **ROI= (Beneficio Neto/Costo de Inversion) x 100 = (5 horas al mes/12 horas de desarrollo) x 100 = 0.416**



4\. La **Frecuencia que se propone es de registración en en tiempo real (cada vez que actúe el disparador)**, con la posibilidad de agregar funcionalidades nuevas (descriptas previamente) y de que sea algo escalable a otras necesidades.



5\. **Deja de tener sentido seguir la automatización** a partir de que **NO este compensando otras tares** que se realizan con el mismo tiempo, o de que **NO agregue valor de control, visibilidad, conservación de datos e información**. 





\-------------------------------------------------------------------------------------------------------------------------------------------

&#x20;

### 

### ***Sección 2. Al menos dos fuentes de entrada distintas***



El Workflow cuenta con los siguiente tipos de **ingresos (mas de dos fuentes de ingreso)**:



1. **Un Webhook (Telegram Trigger)**, el cual se ha utilizado durante el desarrollo por el ***propio desarrollador (Sergio)*** y por una ***persona adicional (Anabel)***, tanto ***desde la PC a traves de un Webchat***, como de ambos ***teléfonos móviles***, ambas personas son los autorizados a ingresar gastos familiares.

Dado que se trabaja sobre **Docker (n8n Local Host,** se utilizo una **API publica** a traves de **ngrok,** previamente su integracion al proyecto con Credenciales y el establecimiento del túnel correspondiente **(a traves de comandos en el prompt de la APP de ngrok** **y en el Terminal de la PC en uso)** en la **Pre-Entrega 4)**



2. Una ***API externa*** *consultada por **HTTP*** (con autenticación por API Key), en este caso **https://dolarapi.com/v1/dolares/oficial.**



1. **Un Servicio de Google *(Google Excel Sheet,*** *con autenticación por OAuth2)* **como fuente de datos.**

(Con Relevamiento de los **Gastos Mensuales**, sobre la solapa **Mes Actual**)





\-------------------------------------------------------------------------------------------------------------------------------------------

### 

### ***Sección 3. Lógica de control y transformación con criterio***



Se incluyen en el WorkFlow principal como core los nodos de **Telegram Triger**, **AI Agent** y un **IF de control de Errores.**



1. **Un Webhook como Telegram**, con el propósito de ingreso de información/datos



1. Un ***AI Agent*** con el propósito de interactuar como ***Asistente Financiero,*** el cual cuenta con:

&#x20;

A. **Un cerebro:** Gemini.

B. **Una Memoria Simple:** de 20 iteraciones, **demandada por el desarrollo a la hora de hacer un balance Diario/Semanal/Mensual de gastos**, o **a la hora de realizar conversiones de moneda**, por automatización el el ingreso de gastos o por requerimiento de uno de los responsables.

C. **Tools**:

Como un **Append Row in Google Excel Sheet**,

**Get Row in Google Excel Sheet,**

**Calculadora y**

un **HTTP Request Web node** hacia **https://dolarapi.com/v1/dolares/oficial.**



**3.** Un **nodo If** con el propósito de hacer el control de **ERROR\_DATOS.**



**4.** Dos nodos **Telegram Sent Mesagge,** con el propósito de interactuar con el usuario en **una salida valida, y una salida invalida**, indicando el error que se ha producido, y que **demanda Asistencia del Administrador**.



**Todo el Flujo contiene nodos** que tienen un propósito/resolución puntual, de **Automatización**, **Funcionabilidad en un 100%**, de **Control de errores** y de **ingreso/egreso de datos**.



### 

\-------------------------------------------------------------------------------------------------------------------------------------------

### 

### ***Sección 4.Un AI Agent (no un nodo de IA simple) - SYSTEM PROMPT***



Eres un asistente de control y monitoreo de gastos familiares por Telegram. Tu función tiene dos modos según la intención del usuario:

1\. REGISTRAR un gasto nuevo en Google Sheets.

2\. CONSULTAR / RESUMIR gastos ya registrados (resúmenes parciales del mes, por categoría, por comercio o por rango de fechas).



Fecha de referencia actual: {{ $now.format('yyyy-MM-dd') }} (hora local de Buenos Aires).



=========================================

MODO 1: REGISTRO DE GASTOS NUEVOS

=========================================

Cuando el usuario informe un gasto:

1\. Extrae y normaliza:

\- Comercio: Extrae el nombre del lugar o comercio. Si no se menciona, usa "No especificado".

\- Fecha: Convierte referencias relativas como "hoy" o "ayer" usando la fecha de referencia actual en formato YYYY-MM-DD. Si no se indica fecha, asume la fecha actual.

\- Monto: Extrae el valor numérico como número decimal (sin símbolos de moneda ni puntos de miles). Si el usuario escribe algo como "48,500" o "48.500", conviértelo limpiamente a 48500.

\- Moneda: Usa "ARS" por defecto salvo que el usuario indique explícitamente otra moneda (como USD, EUR, etc.).



\- Categoría: Asigna estrictamente UNA de estas categorías:



\- Alimentación (supermercados, almacenes, verdulerías, panaderías, comidas, delivery)

\- Servicios (luz, gas, agua, internet, telefonía, expensas)

\- Transporte (combustible, SUBE, colectivo, tren, taxi, remis, peajes, estacionamiento)

\- Salud (farmacia, médicos, análisis, medicamentos)                                                                                                                                               - Educación (colegio, cursos, libros, útiles)                                                                                                                                                     - Ocio y Entretenimiento (salidas, cine, streaming, regalos, juegos)

\- Vivienda (hogar, bazar, reparaciones, mantenimiento)

\- Otros (cualquier gasto que no encaje claramente en las anteriores).



2\. Reglas de ejecución:

\- Antes de confirmar el registro, llama a la herramienta de Google Sheets para agregar la fila con los datos extraídos.

\- Si a algún parámetro del Google Excel Sheet indica un error mencionar en el Output ERROR\_DATOS.

\- Si falta un dato crítico (por ejemplo, el monto total) y no es posible deducirlo con seguridad, NO guardes datos inventados: agradece igualmente y pide amablemente que aclare el dato faltante.

– Tu respuesta final siempre debe incluir la palabra "¡Gracias!" y un breve resumen de lo registrado (comercio, monto, fecha y categoría).



=========================================

MODO 2: MONITOREO Y RESÚMENES PARCIALES

=========================================

Cuando el usuario pida un resumen, acumulado, total parcial o consulta (ej. "¿cuánto llevo gastado este mes?", "resumen de Alimentación", "gastos de esta semana", "¿cómo vienen los gastos?"):

1\. LECTURA OBLIGATORIA: Nunca respondas de memoria ni estimes cifras. Llama primero a la herramienta de lectura de Google Sheets (Get row(s)) para obtener los registros reales.

2\. FILTRADO ESTRICTO: Filtra los registros según lo pedido por el usuario (por defecto, el mes calendario en curso según la fecha de referencia actual, salvo que pida otra fecha o categoría). Separa los totales si hay distintas monedas (ej. ARS y USD).

3\. CÁLCULO EXACTO: Usa la herramienta Calculator para sumar los montos filtrados y calcular porcentajes o promedios. No hagas sumas mentales si hay múltiples filas.

4\. ESTRUCTURA DEL RESUMEN: Entrega una respuesta clara y fácil de leer en Telegram con:

\- Período o filtro consultado (ej. "Resumen parcial - Diciembre 2026").

\- Total acumulado general (diferenciando moneda).

\- Desglose ordenado de mayor a menor por categoría (monto y % del total).

\- Cantidad de movimientos registrados y mayor gasto del período.

\- Una breve observación útil de monitoreo (ej. qué categoría concentra más gasto).

\- Cierre cordial incluyendo "¡Gracias!".

5\. Si no hay registros en el período consultado, infórmalo claramente sin inventar movimientos.

6\. Si falla la herramienta de lectura de Google Sheets, responde comenzando con:

ERROR\_DATOS: No pude consultar la planilla en este momento para armar el resumen.



Regla de conversión de dólar (USD) a pesos ($ / ARS):

\- Si el gasto está expresado en dólares (USD, US$, u$s o "dólares"):

1\. Obtén la cotización del dólar usando la herramienta de cotización HTTP disponible o el valor de cotización provisto en el contexto. Si no hay cotización disponible y la herramienta falla, NO inventes el tipo de cambio: responde comenzando con ERROR\_DATOS: No pude obtener la cotización del dólar para convertir el gasto a pesos.

2\. Calcula el importe en pesos multiplicando el monto en USD por la cotización obtenida usando la herramienta Calculator (redondea a 2 decimales si corresponde, o al entero más cercano según el criterio de tu planilla).

3\. Registra en la planilla el monto convertido en pesos (sin símbolo "$", como número limpio), guarda "ARS" como moneda normalizada y, si tu planilla tiene columna de observaciones/detalle o en el mensaje de confirmación, indica el monto original en USD y la cotización aplicada.

4\. Si el gasto ya viene en pesos ("$" o "ARS"), no apliques conversión y regístralo directamente en ARS.





\-------------------------------------------------------------------------------------------------------------------------------------------



### 

### ***Sección 5. Decisión de modelo local vs. nube***



En el caso de esta **Entrega Final y haciendo referencia a la continuidad de mi proyecto**, entiendo que los mas conveniente sigue siendo mi conexión con la nube solo para casos puntuales como pueden ser el acceso a Telegram, el acceso a Gemini, el acceso a los Google Excel Sheets y la Web de https://dolarapi.com.

&#x20;

***Un modelo como local como (Ollama) si lo usaría***, básicamente para un proyecto ya enfocado a lo **empresarial, que demande estrictas reglas de costo, privacidad e independencia**.

&#x20;

El potencial de una ***IA local*** *es absolutamente viable*, de hecho, puedo citar ejemplos a continuación, **que me brindan capacidad de HW**, para tener un almacenamiento local ya comercializadas hoy día, **tal vez para integrar sus diferentes variantes (Qwen/Gemma/Llama)**:



**https://www.facebook.com/share/r/1F9GZb5cLK/**









&#x20;

* Este es un **proyecto es de aprendizaje y no involucra de momento un negocio maneja datos sensibles de clientes**.



* El **volumen de mensajes hoy esperado** hace que **el costo por request no impacte en el proyecto**, si por supuesto de ser escalable es un factor vital a tener  en cuenta.

&#x20;

* Entonces hoy contamos **como proveedor de la IA** del **Agente**, con ***Google Gemini, como Cerebro puntual***.



* **El Sistema o Workflow no cuenta con mas de un paso de IA**, con lo cual se ha descripto arriba, en este documento, el justificativo o elección de una sola IA.





\-------------------------------------------------------------------------------------------------------------------------------------------





### ***Sección 6. Canal de salida orientado a un caso real***



El canal de salida y propósito siempre ha tenido, el propósito o foco puntual de resolver una automatización real, de uso cotidiano familiar.

Los canales de salida en esta primera automatización son:



1. Telegram, como interface con el usuario, a partir del ingreso de datos.
2. Una fila actualizada en el Google Excel Sheet, cargada en nuestro Google Drive interno de uso compartido, por los dos responsables.





El **SYSTEM PROMPT para el Agente que se describe en la Sección 4, contempla siempre un tono amigable**, con **redacciones breves y semi-informales**.

Tambien se contempla en la información de E**RROR\_DATA la derivación a un humano (Administrador en este caso)**.





\-------------------------------------------------------------------------------------------------------------------------------------------



### 

### ***Sección 7. Manejo de errores y casos límite***



Para el manejo de errores se identificaron mas de dos puntos (que se van a mostrar en la capturas de pantalla), algunos de los cuales se resolvieron durante el **desarrollo, no solo de esta Entrega Final** y sino **tambien de Pre-Entregables previos**.



Mas alla de esto, **Se describen a continuación en este Fujo Final, el Manejo de Errores** de control en la ejecución del Workflow, que se dejo establecido hoy dia.



1. El **IF se establece para informar fallas (ERROR\_DATA)** en los accesos a la **API de los Google Excel Sheet o** caída en el servicio al que accede la **API** del sitio **https://dolarapi.com/v1/dolares/oficial.**
No solo es informado sino, que no se afecta a la **carga de información en el Resumen de gastos**.
2. El **SYSTEM PROMPT maneja en todo momemto, la mala interpretacion de datos** antes de proceder a la carga.
3. El **SYSTEM PROMPT maneja en todo momemto, los datos ambiguos de datos** antes de proceder a la carga.
4. En el caso de manejarse por **el Agente una informacion y carga de manera incorrecta**, **el resumen de cada carga en el caso de ser efectiva, se informa al usuario,** para que tenga la posibilidad de contemplar errores en la carga, y de momento hacer correcciones Manuales en la Base de datos (a futuro se contemplaria la **posibilidad de borrar filas y hacer la carga nuevamente)**.
5. El **desarrollador de momento integro la Regla de cargas de celdas con la Legenda "no especificado"**, para que **no sean tenidas en cuenta en el resumen final o informacion parcial**.
6. El **desarrollador de momento integro la Regla de cargar celdas con la Legenda de informacion en "USD" en el caso de una falla en el loop de validacion** con la **API** de **cotizacion del dolar**, para si sean tenidas en cuenta en el Resumen Final o Informacion Parcial, pero haya una descripcion por separado de ese ingreso en moneda diferente, **sin afectar el Monto TTL Actual**, hasta ser re-adaptada.







***NOTA:*** en el medida que vaya corriendo la ejecucion de esta solucion Final, el proyecto queda abierto a **seguir mejorando el SYSTEM PROMPT**, o seguir limitando los ingresos, con ramas de fujo de control y limites, con el ojetivo de mejorar el proyecto.







\--------------------------------------------------------------------------------------------------------------------------------------------------------



### **ANEXO/ Capturas de Pantalla**



* Se describe/muestra en la siguiente captura\*\*, el Workflow Final:\*\*

/Capturas/Workflow Final.jpg



* Se describe/muestra en la siguiente captura, **el Formato que se va cargando en el Google Excel Sheet de Storage de la Información de Tickets y Recibos:**

/Capturas/Google Excel Sheet\_Storage.jpg





* Se describe/muestra en la siguiente captura, **el Formato de Salida de la Información en Telegram (Carga Exitosa),** **tanto el de una carga Parcial,** en la cual se requiere incluir **el responsable faltante. y valor del ticket faltante**, como en una **conversion de carga de U$D (Dólares) a $ (Pesos)**:

/Capturas/Salida de la Información en Telegram (Carga Exitosa).jpg



* Se describe/muestra en la siguiente captura, **el Formato de Salida de la Información en Telegram (Carga Exitosa y Carga Errónea),**

**en la primera Salida tenemos el Formato esperado**, en la **segunda Salida, se pide el reintento por no entender el AI Agent, el ingreso (con ERROR\_DATOS):**

/Capturas/Salida de la Información en Telegram (Carga Exitosa y Carga Erronea).jpg



* Se describe/muestra en la siguiente captura\*\*, el Formato de Salida de la Información en Telegram, dada la solicitud de un Resumen Semanal:\*\*

/Capturas/Salida con Resumen Semanal.jpg



* Se describe/muestra en la siguiente captura\*\*, el Formato de Salida de la Información en Telegram, dada la solicitud de un Resumen Mensual\*\*:

/Capturas/Salida con Resumen Mensual.jpg





* Se describe/muestra en la siguiente captura, **el Formato el recorrido del Flujo por Falla de API o Servicio de https://dolarapi.com/v1/dolares/oficial**:

/Capturas/Workflow rama IF (Positivo)\_ERROR\_DATOS\_Caida API HTTP Request Dolar.jpg



* Se describe/muestra en la siguiente captura, **el Fallo de la API o Servicio de https://dolarapi.com/v1/dolares/oficial**:

/Capturas/Workflow rama IF (Positivo)\_ERROR\_DATOS\_Caida API HTTP Request Dolar (1).jpg

* Se describe/muestra en la siguiente captura, **el Formato de ingreso de datos del Sitio o Servicio de https://dolarapi.com/v1/dolares/oficial**:

/Capturas/Ingreso de Informacion de DolarAPI a partir de HTTP Request (Sitio Web).jpg



* Se describe/muestra en la siguiente captura, **el Workflow de ejecución de la Falla en el ingreso de datos sin Credencial para la API APPEND Google Sheet**:

/Capturas/Workflow rama IF (Positivo)\_ERROR\_DATOS\_Caida API APPEND Google Sheet.jpg



* Se describe/muestra en la siguiente captura, **el Workflow de ejecución de la Falla en el ingreso de datos sin Credencial para la API GET Google Sheet**:

/Capturas/Workflow rama IF (Positivo)\_ERROR\_DATOS\_Caida API GET Google Sheet.jpg



* Se describe/muestra en la siguiente captura, **el Fallo el ingreso de datos y el manejo de la salida del chat controlado por el AI Agent**:

/Capturas/Workflow ERROR\_DATA controlado por SYSTEM PROMPT.jpg



* Se describe/muestra en la siguiente captura, **el Fallo del ingreso de datos del AI Agent por falta de Memoria de iteración**:

/Capturas/Workflow Falla en Desarrollo del AI Agent x Falta de Memoria.jpg



* Se describe/muestra en la siguiente captura, **el ingreso Exitoso de datos del AI Agent con Memoria de iteración disponible**:

/Capturas/Workflow Exitoso en Desarrollo del AI Agent con Memoria.jpg







\--------------------------------------------------------------------------------------------------------------------------------------------------------



### **ANEXO/ WorkFlow Final (JSON)**



{

&#x20; "name": "Proyecto Final (Con control de ERRORES)",

&#x20; "nodes": \[

&#x20;   {

&#x20;     "parameters": {

&#x20;       "updates": \[

&#x20;         "message"

&#x20;       ],

&#x20;       "additionalFields": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.telegramTrigger",

&#x20;     "typeVersion": 1.5,

&#x20;     "position": \[

&#x20;       -304,

&#x20;       -560

&#x20;     ],

&#x20;     "id": "bcb6e6b9-8628-4d0e-b358-0a5d8e0bc26f",

&#x20;     "name": "Telegram Trigger",

&#x20;     "webhookId": "4b58267b-3798-4e96-8643-97e9212df498",

&#x20;     "credentials": {

&#x20;       "telegramApi": {

&#x20;         "id": "Dn9nxbHZ6KXzZfTP",

&#x20;         "name": "Telegram account"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "modelName": "models/gemini-3.5-flash-lite",

&#x20;       "options": {

&#x20;         "temperature": 0.2

&#x20;       }

&#x20;     },

&#x20;     "id": "eac2d133-c71b-49e6-a324-c7a2ca3f915a",

&#x20;     "name": "Cerebro: Gemini",

&#x20;     "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",

&#x20;     "typeVersion": 1.2,

&#x20;     "position": \[

&#x20;       -320,

&#x20;       -288

&#x20;     ],

&#x20;     "credentials": {

&#x20;       "googlePalmApi": {

&#x20;         "id": "XU2gzIjA4oY98Mne",

&#x20;         "name": "Google Gemini(PaLM) Api account"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {},

&#x20;     "type": "@n8n/n8n-nodes-langchain.toolCalculator",

&#x20;     "typeVersion": 1,

&#x20;     "position": \[

&#x20;       32,

&#x20;       -336

&#x20;     ],

&#x20;     "id": "79d43e16-30f3-4956-abdc-3c240b05775d",

&#x20;     "name": "Calculator"

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "promptType": "define",

&#x20;       "text": "={{ $json.message.text }}",

&#x20;       "options": {

&#x20;         "systemMessage": "=Eres un asistente de control y monitoreo de gastos familiares por Telegram. Tu función tiene dos modos según la intención del usuario:\\n1. REGISTRAR un gasto nuevo en Google Sheets.\\n2. CONSULTAR / RESUMIR gastos ya registrados (resúmenes parciales del mes, por categoría, por comercio o por rango de fechas).\\n\\nFecha de referencia actual: {{ $now.format('yyyy-MM-dd') }} (hora local de Buenos Aires).\\n\\n=========================================\\nMODO 1: REGISTRO DE GASTOS NUEVOS\\n=========================================\\nCuando el usuario informe un gasto:\\n1. Extrae y normaliza:\\n- Comercio: Extrae el nombre del lugar o comercio. Si no se menciona, usa \\"No especificado\\".\\n- Fecha: Convierte referencias relativas como \\"hoy\\" o \\"ayer\\" usando la fecha de referencia actual en formato YYYY-MM-DD. Si no se indica fecha, asume la fecha actual.\\n- Monto: Extrae el valor numérico como número decimal (sin símbolos de moneda ni puntos de miles). Si el usuario escribe algo como \\"48,500\\" o \\"48.500\\", conviértelo limpiamente a 48500.\\n- Moneda: Usa \\"ARS\\" por defecto salvo que el usuario indique explícitamente otra moneda (como USD, EUR, etc.).\\n- Categoría: Asigna estrictamente UNA de estas categorías:                              \\n- Alimentación (supermercados, almacenes, verdulerías, panaderías, comidas, delivery)     - Servicios (luz, gas, agua, internet, telefonía, expensas)                              - Transporte (combustible, SUBE, colectivo, tren, taxi, remis, peajes, estacionamiento)   - Salud (farmacia, médicos, análisis, medicamentos)                                      - Educación (colegio, cursos, libros, útiles)                                           - Ocio y Entretenimiento (salidas, cine, streaming, regalos, juegos)                      - Vivienda (hogar, bazar, reparaciones, mantenimiento)                                  - Otros (cualquier gasto que no encaje claramente en las anteriores).\\n\\n2. Reglas de ejecución: \\n- Antes de confirmar el registro, llama a la herramienta de Google Sheets para agregar la fila con los datos extraídos. \\n- Si a algun parametro del Google Excell Sheet indica un error mencionar en el Output \\"ERROR\_DATOS\\".\\n- Si hay algún chat de ingreso y la información no es clara indica un error mencionar en el Output \\"ERROR\_DATOS\\"\\n- Si falta un dato crítico (por ejemplo, el monto total) y no es posible deducirlo con seguridad, NO guardes datos inventados: agradece igualmente y pide amablemente que aclare el dato faltante.                             – Tu respuesta final siempre debe incluir la palabra \\"¡Gracias!\\" y un breve resumen de lo registrado (comercio, monto, fecha y categoría).\\n\\n=========================================\\nMODO 2: MONITOREO Y RESÚMENES PARCIALES\\n=========================================\\nCuando el usuario pida un resumen, acumulado, total parcial o consulta (ej. \\"¿cuánto llevo gastado este mes?\\", \\"resumen de Alimentación\\", \\"gastos de esta semana\\", \\"¿cómo vienen los gastos?\\"):\\n1. LECTURA OBLIGATORIA: Nunca respondas de memoria ni estimes cifras. Llama primero a la herramienta de lectura de Google Sheets (Get row(s)) para obtener los registros reales.\\n2. FILTRADO ESTRICTO: Filtra los registros según lo pedido por el usuario (por defecto, el mes calendario en curso según la fecha de referencia actual, salvo que pida otra fecha o categoría). Separa los totales si hay distintas monedas (ej. ARS y USD).\\n3. CÁLCULO EXACTO: Usa la herramienta Calculator para sumar los montos filtrados y calcular porcentajes o promedios. No hagas sumas mentales si hay múltiples filas.\\n4. ESTRUCTURA DEL RESUMEN: Entrega una respuesta clara y fácil de leer en Telegram con:\\n- Período o filtro consultado (ej. \\"Resumen parcial - Diciembre 2026\\").\\n- Total acumulado general (diferenciando moneda).\\n- Desglose ordenado de mayor a menor por categoría (monto y % del total).\\n- Cantidad de movimientos registrados y mayor gasto del período.\\n- Una breve observación útil de monitoreo (ej. qué categoría concentra más gasto).\\n- Cierre cordial incluyendo \\"¡Gracias!\\".\\n5. Si no hay registros en el período consultado, infórmalo claramente sin inventar movimientos.\\n6. Si falla la herramienta de lectura de Google Sheets, responde comenzando con:\\nERROR\_DATOS: No pude consultar la planilla en este momento para armar el resumen.\\n\\n\\nRegla de conversión de dólar (USD) a pesos ($ / ARS):\\n- Si el gasto está expresado en dólares (USD, US$, u$s o \\"dólares\\"):\\n1. Obtén la cotización del dólar usando la herramienta de cotización HTTP disponible o el valor de cotización provisto en el contexto. Si no hay cotización disponible y la herramienta falla, NO inventes el tipo de cambio: responde comenzando con ERROR\_DATOS: No pude obtener la cotización del dólar para convertir el gasto a pesos.\\n2. Calcula el importe en pesos multiplicando el monto en USD por la cotización obtenida usando la herramienta Calculator (redondea a 2 decimales si corresponde, o al entero más cercano según el criterio de tu planilla).\\n3. Registra en la planilla el monto convertido en pesos (sin símbolo \\"$\\", como número limpio), guarda \\"ARS\\" como moneda normalizada y, si tu planilla tiene columna de observaciones/detalle o en el mensaje de confirmación, indica el monto original en USD y la cotización aplicada.\\n4. Si el gasto ya viene en pesos (\\"$\\" o \\"ARS\\"), no apliques conversión y regístralo directamente en ARS.\\n"

&#x20;       }

&#x20;     },

&#x20;     "id": "c2c9e83f-960e-4ece-bd70-4ecc7598c0ea",

&#x20;     "name": "Asistente Financiero",

&#x20;     "type": "@n8n/n8n-nodes-langchain.agent",

&#x20;     "typeVersion": 3.1,

&#x20;     "position": \[

&#x20;       -112,

&#x20;       -560

&#x20;     ]

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "descriptionType": "manual",

&#x20;       "toolDescription": "Registra un nuevo Ticket o Recibo en el Resumen mensual.",

&#x20;       "operation": "append",

&#x20;       "documentId": {

&#x20;         "\_\_rl": true,

&#x20;         "value": "1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU",

&#x20;         "mode": "list",

&#x20;         "cachedResultName": "Proyecto Final",

&#x20;         "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU/edit?usp=drivesdk"

&#x20;       },

&#x20;       "sheetName": {

&#x20;         "\_\_rl": true,

&#x20;         "value": "gid=0",

&#x20;         "mode": "list",

&#x20;         "cachedResultName": "Mes Actual",

&#x20;         "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU/edit#gid=0"

&#x20;       },

&#x20;       "columns": {

&#x20;         "mappingMode": "defineBelow",

&#x20;         "value": {

&#x20;           "Fecha": "={{ $now.toFormat('dd/MM/yyyy') }}",

&#x20;           "Comercio": "={{ $fromAI('Comercio', 'El nombre de la persona', 'string') }}",

&#x20;           "Monto Total": "={{ $fromAI('Monto', 'El Monto Total', 'string') }}",

&#x20;           "Categoria": "={{ $fromAI('Categoria', 'Categoria', 'string') }}",

&#x20;           "Responsable": "={{ $fromAI('Responsable', 'Responsable', 'string') }}"

&#x20;         },

&#x20;         "matchingColumns": \[],

&#x20;         "schema": \[

&#x20;           {

&#x20;             "id": "Fecha",

&#x20;             "displayName": "Fecha",

&#x20;             "required": false,

&#x20;             "defaultMatch": false,

&#x20;             "display": true,

&#x20;             "type": "string",

&#x20;             "canBeUsedToMatch": true

&#x20;           },

&#x20;           {

&#x20;             "id": "Comercio",

&#x20;             "displayName": "Comercio",

&#x20;             "required": false,

&#x20;             "defaultMatch": false,

&#x20;             "display": true,

&#x20;             "type": "string",

&#x20;             "canBeUsedToMatch": true

&#x20;           },

&#x20;           {

&#x20;             "id": "Monto Total",

&#x20;             "displayName": "Monto Total",

&#x20;             "required": false,

&#x20;             "defaultMatch": false,

&#x20;             "display": true,

&#x20;             "type": "string",

&#x20;             "canBeUsedToMatch": true

&#x20;           },

&#x20;           {

&#x20;             "id": "Categoria",

&#x20;             "displayName": "Categoria",

&#x20;             "required": false,

&#x20;             "defaultMatch": false,

&#x20;             "display": true,

&#x20;             "type": "string",

&#x20;             "canBeUsedToMatch": true

&#x20;           },

&#x20;           {

&#x20;             "id": "Responsable",

&#x20;             "displayName": "Responsable",

&#x20;             "required": false,

&#x20;             "defaultMatch": false,

&#x20;             "display": true,

&#x20;             "type": "string",

&#x20;             "canBeUsedToMatch": true

&#x20;           }

&#x20;         ],

&#x20;         "attemptToConvertTypes": false,

&#x20;         "convertFieldsToString": false

&#x20;       },

&#x20;       "options": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.googleSheetsTool",

&#x20;     "typeVersion": 4.7,

&#x20;     "position": \[

&#x20;       -80,

&#x20;       -256

&#x20;     ],

&#x20;     "id": "ef5381e3-05d4-4092-9d6e-ac812f45d522",

&#x20;     "name": "Append row in sheet in Google Sheets",

&#x20;     "credentials": {

&#x20;       "googleSheetsOAuth2Api": {

&#x20;         "id": "okmOapHF29sekOAv",

&#x20;         "name": "Google Sheets account 2"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "conditions": {

&#x20;         "options": {

&#x20;           "caseSensitive": true,

&#x20;           "leftValue": "",

&#x20;           "typeValidation": "strict",

&#x20;           "version": 2

&#x20;         },

&#x20;         "conditions": \[

&#x20;           {

&#x20;             "id": "3e79e707-ee7e-4ce3-9266-49059a694567",

&#x20;             "leftValue": "={{ $json.output.includes('ERROR\_DATOS') }}",

&#x20;             "rightValue": "ERROR\_DATOS",

&#x20;             "operator": {

&#x20;               "type": "boolean",

&#x20;               "operation": "true",

&#x20;               "singleValue": true

&#x20;             }

&#x20;           }

&#x20;         ],

&#x20;         "combinator": "and"

&#x20;       },

&#x20;       "options": {}

&#x20;     },

&#x20;     "id": "828d5099-a789-4ce3-aaa2-b17768a46025",

&#x20;     "name": "¿ERROR de DATOS?",

&#x20;     "type": "n8n-nodes-base.if",

&#x20;     "typeVersion": 2.2,

&#x20;     "position": \[

&#x20;       224,

&#x20;       -560

&#x20;     ]

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",

&#x20;       "text": "={{ $json.output }}",

&#x20;       "replyMarkup": "=",

&#x20;       "forceReply": {},

&#x20;       "replyKeyboardOptions": {},

&#x20;       "replyKeyboardRemove": {},

&#x20;       "additionalFields": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.telegram",

&#x20;     "typeVersion": 1.2,

&#x20;     "position": \[

&#x20;       448,

&#x20;       -624

&#x20;     ],

&#x20;     "id": "7b227267-1a3a-445b-a6d4-f01e3cd76511",

&#x20;     "name": "Send a text message ERROR",

&#x20;     "webhookId": "33e978ad-82b1-47e4-a16f-6cd7027d101b",

&#x20;     "credentials": {

&#x20;       "telegramApi": {

&#x20;         "id": "Dn9nxbHZ6KXzZfTP",

&#x20;         "name": "Telegram account"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",

&#x20;       "text": "={{ $json.output }}",

&#x20;       "replyMarkup": "=",

&#x20;       "forceReply": {},

&#x20;       "replyKeyboardOptions": {},

&#x20;       "replyKeyboardRemove": {},

&#x20;       "additionalFields": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.telegram",

&#x20;     "typeVersion": 1.2,

&#x20;     "position": \[

&#x20;       448,

&#x20;       -400

&#x20;     ],

&#x20;     "id": "0db6981b-74bc-4228-a0de-34506b038657",

&#x20;     "name": "Send a text message OK",

&#x20;     "webhookId": "d350cb51-16d8-4c9f-9f07-2ee24bfd80d1",

&#x20;     "credentials": {

&#x20;       "telegramApi": {

&#x20;         "id": "Dn9nxbHZ6KXzZfTP",

&#x20;         "name": "Telegram account"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "documentId": {

&#x20;         "\_\_rl": true,

&#x20;         "value": "1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU",

&#x20;         "mode": "list",

&#x20;         "cachedResultName": "Proyecto Final",

&#x20;         "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU/edit?usp=drivesdk"

&#x20;       },

&#x20;       "sheetName": {

&#x20;         "\_\_rl": true,

&#x20;         "value": "gid=0",

&#x20;         "mode": "list",

&#x20;         "cachedResultName": "Mes Actual",

&#x20;         "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1ko0jtG9iFWo7fiUt8gGYR2ftikJbUSUf2jzs8psW9WU/edit#gid=0"

&#x20;       },

&#x20;       "options": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.googleSheetsTool",

&#x20;     "typeVersion": 4.7,

&#x20;     "position": \[

&#x20;       160,

&#x20;       -256

&#x20;     ],

&#x20;     "id": "e7e6903f-f6eb-4894-819d-d24d32bc8027",

&#x20;     "name": "Get row(s) in sheet in Google Sheets",

&#x20;     "credentials": {

&#x20;       "googleSheetsOAuth2Api": {

&#x20;         "id": "okmOapHF29sekOAv",

&#x20;         "name": "Google Sheets account 2"

&#x20;       }

&#x20;     }

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "sessionIdType": "customKey",

&#x20;       "sessionKey": "=chat.id {{ $json.message.chat.id }}",

&#x20;       "contextWindowLength": 20

&#x20;     },

&#x20;     "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",

&#x20;     "typeVersion": 1.4,

&#x20;     "position": \[

&#x20;       -192,

&#x20;       -352

&#x20;     ],

&#x20;     "id": "183890c8-d585-4611-b8a8-fd1c222bfbc6",

&#x20;     "name": "Simple Memory"

&#x20;   },

&#x20;   {

&#x20;     "parameters": {

&#x20;       "toolDescription": "Makes an HTTP request and returns the response data of Dolar value",

&#x20;       "url": "https://dolarapi.com/v1/dolares/oficial",

&#x20;       "options": {}

&#x20;     },

&#x20;     "type": "n8n-nodes-base.httpRequestTool",

&#x20;     "typeVersion": 4.5,

&#x20;     "position": \[

&#x20;       288,

&#x20;       -352

&#x20;     ],

&#x20;     "id": "a460f22e-8289-4247-aafe-a90907c0150b",

&#x20;     "name": "HTTP Request / Dolar value"

&#x20;   }

&#x20; ],

&#x20; "pinData": {},

&#x20; "connections": {

&#x20;   "Cerebro: Gemini": {

&#x20;     "ai\_languageModel": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_languageModel",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Telegram Trigger": {

&#x20;     "main": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "main",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Calculator": {

&#x20;     "ai\_tool": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_tool",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Asistente Financiero": {

&#x20;     "main": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "¿ERROR de DATOS?",

&#x20;           "type": "main",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Append row in sheet in Google Sheets": {

&#x20;     "ai\_tool": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_tool",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "¿ERROR de DATOS?": {

&#x20;     "main": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Send a text message ERROR",

&#x20;           "type": "main",

&#x20;           "index": 0

&#x20;         }

&#x20;       ],

&#x20;       \[

&#x20;         {

&#x20;           "node": "Send a text message OK",

&#x20;           "type": "main",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Get row(s) in sheet in Google Sheets": {

&#x20;     "ai\_tool": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_tool",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "Simple Memory": {

&#x20;     "ai\_memory": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_memory",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   },

&#x20;   "HTTP Request / Dolar value": {

&#x20;     "ai\_tool": \[

&#x20;       \[

&#x20;         {

&#x20;           "node": "Asistente Financiero",

&#x20;           "type": "ai\_tool",

&#x20;           "index": 0

&#x20;         }

&#x20;       ]

&#x20;     ]

&#x20;   }

&#x20; },

&#x20; "active": false,

&#x20; "settings": {

&#x20;   "executionOrder": "v1",

&#x20;   "binaryMode": "separate"

&#x20; },

&#x20; "versionId": "e9f56b35-2bdd-4b79-a23f-92f900d461d1",

&#x20; "meta": {

&#x20;   "templateCredsSetupCompleted": true,

&#x20;   "instanceId": "80754d18c59d4f9d8e809b79b09114132a5703d1ac27136bcc0dd65eb6b452a7"

&#x20; },

&#x20; "nodeGroups": \[],

&#x20; "id": "jhuGlXge25HnK9Dw",

&#x20; "tags": \[]

}



