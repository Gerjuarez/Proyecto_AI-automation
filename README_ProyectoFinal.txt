Nombre del caso elegido : 
Asesoria de inversiones


Qué dispara el workflow (trigger): 
El worflow lo dispara un formulario.


Descripción de cada nodo (2–3 líneas por nodo):
1. Trigger: Un formulario que recoge informacion del cliente.
2. Edit fields: toma los siguentes datos (Nombre-Apellido-Correo-Inversion-Perfil) provenientes del formulario y el tiempo.
3. HTTP request: nodo que recibe informacion de una API y se refleja en un output con datos.

luego tenemos dos caminos: uno por si la api falla y el otro por si todo responde correctamente.

Caso 1°

1.Agente AI: la LLM recibe el error y elobora un msj con el error detectado, realiza un diagnostico e indica los pasos a seguir para arreglarlo. 
2.GMail: Recibe el mensaje elaborado por la LLM y envia el mail. 
3.Edit fields2: Seleciona el dato de ESTADO como error.
4.Sheet: Guarga los datos de los flujos erroneos y de los flujos exitosos.

Caso 2°

1.Editfiels1: Toma solo el dato de si el cliente es de "perfil" conservador o agresivo.
2.If: divide en dos ramas el flujo, si el cliente seleciona que es agresivo, con un LLM se le elabora un mail para deribarlo con otro asesor; si es concervador la LLM elabora un mail para concretar un cita a traves de google calendar.
3.Gmail: en ambos casos se envia el mail generado por la LLM.
4.Sheets: se guardan datos de los clientes recibidos.
5.Edit fields3: Marca como exitos el estado del flujo.



Qué evalúa el condicional y por qué:
La condicion IF evalua si el dato recibido es verdadero para continuar con una notificacion.


Cómo configuraste la notificación:
La configure con mi cuenta de GMAIL de GOOGLE.


Buenas prácticas aplicadas (credenciales, logs, idempotencia):
Como este workflow solo realiza operaciones de lectura (GET), es inherentemente idempotente, ya que múltiples solicitudes no alteran el estado del sistema.


<--------------->


