<html>
<body>
<h2>Justificación: ¿por qué <code>Pet</code> como Subject?</h2>
<p>Dentro del dominio, el cambio de estado de una mascota (<code>updateStatus()</code>) es el evento que impacta a <strong>más actores distintos al mismo tiempo</strong>: disponible → en proceso de solicitud → en período de prueba → adoptada → devuelta. Cada una de estas transiciones interesa a partes distintas del sistema:</p>
<ul>
<li><strong><code>Shelter</code></strong>: necesita actualizar su inventario y disponibilidad.</li>
<li><strong><code>Veterinarian</code></strong> asignado: necesita iniciar o continuar el seguimiento post-adopción cuando el estado pasa a "adoptada".</li>
<li><strong><code>Adopter</code></strong>: necesita saber si su solicitud de adopción o de prueba avanzó.</li>
<li><strong>Sistema de notificaciones</strong>: necesita disparar un aviso por el canal correspondiente.</li>
</ul>
<p>Sin Observer, <code>Pet</code> tendría que conocer explícitamente a cada uno de estos actores y llamarlos uno por uno, generando alto acoplamiento y obligando a modificar <code>Pet</code> cada vez que se agregue un nuevo tipo de interesado. Con Observer, <code>Pet</code> simplemente notifica a una lista de observadores genéricos, sin conocer sus tipos concretos.</p>
<h2>Relación con el patrón Strategy existente</h2>
<p>El proyecto ya cuenta con <code>NotificationStrategy</code> (Strategy) para definir <strong>el canal</strong> por el cual se envía un aviso (email, SMS, push). Observer resuelve un problema distinto: decidir <strong>quién debe enterarse</strong> de un cambio de estado. Ambos patrones se integran mediante una clase puente, <code>NotificationObserver</code>, que:</p>
<ol>
<li>Implementa <code>PetObserver</code> y recibe la notificación del cambio de estado.</li>
<li>Arma un objeto <code>Notification</code> con la información del evento.</li>
<li>Delega el envío a la <code>NotificationStrategy</code> configurada.</li>
</ol>
<p>De esta forma, Observer decide <strong>que</strong> hay que avisar, y Strategy decide <strong>cómo</strong> se envía ese aviso — sin que ninguna de las dos clases conozca los detalles internas de la otra.</p>
<h2>Estructura propuesta</h2>
<p>Se usan interfaces <strong>genéricas</strong> <code>Subject</code> y <code>Observer</code> (no específicas de <code>Pet</code>), para que el diseño quede listo desde ya para que otras clases (<code>AdoptionRequest</code>, <code>ShelterEvent</code>) puedan ser Subject en el futuro sin crear nuevas interfaces.</p>
<h3>Interfaz <code>Subject</code></h3>
<pre><code>&lt;&lt;interface&gt;&gt; Subject
+ attach(o: Observer)
+ detach(o: Observer)
+ notifyObservers(eventType: string)
</code></pre>
<h3>Interfaz <code>Observer</code></h3>
<pre><code>&lt;&lt;interface&gt;&gt; Observer
+ update(subject: Subject, eventType: string)
</code></pre>
<h3>Cambios en <code>Pet</code> (implementa <code>Subject</code>)</h3>
<ul>
<li><code>- observers : List&lt;Observer&gt;</code></li>
<li><code>+ attach(o: Observer)</code></li>
<li><code>+ detach(o: Observer)</code></li>
<li><code>+ notifyObservers(eventType: string)</code></li>
<li><code>updateStatus()</code> invoca internamente a <code>notifyObservers()</code> tras aplicar el cambio de estado.</li>
<li><code>Pet ⇢ Subject</code> (realización): <code>Pet</code> no solo declara estos métodos por la flecha, los <strong>implementa</strong> de verdad.</li>
</ul>
<p>Nota importante: como <code>update(subject: Subject, eventType: string)</code> recibe el parámetro tipado como <code>Subject</code> genérico (no como <code>Pet</code>), cada observador concreto que necesite datos propios de <code>Pet</code> (por ejemplo <code>petId</code> o <code>adoptionStatus</code>) debe verificar el tipo internamente (<code>instanceof Pet</code>) antes de castear. Es el mismo trade-off del Observer clásico de Java (<code>Observable</code>/<code>Observer</code>): se gana reutilización total de las interfaces a cambio de un poco de tipado fuerte dentro del método.</p>
<h3>Observadores concretos (implementan <code>Observer</code>)</h3>

Clase | Rol como observador
-- | --
Shelter | Actualiza disponibilidad/inventario cuando cambia el estado de una mascota que administra
Veterinarian | Activa el seguimiento post-adopción cuando el evento indica "adoptada"
NotificationObserver | Traduce el evento en una Notification y la envía vía NotificationStrategy a los User interesados (incluye a Adopter)


<p><strong>Nota:</strong> <code>Adopter</code> no implementa <code>Observer</code> directamente, aunque también le interesa el cambio de estado de una mascota. Como <code>Adopter</code> hereda de <code>User</code>, y el canal de notificaciones ya está diseñado para enviar mensajes a cualquier <code>User</code> (<code>NotificationStrategy.sendMessage(p1: string, p2: User)</code>), agregarlo como Observer directo sería redundante: el mismo evento le llegaría dos veces (una como Observer, otra como destinatario de la <code>Notification</code>).</p>
<p><code>Veterinarian</code> <strong>también hereda de <code>User</code></strong>, por lo que igualmente podría recibir avisos por ese mismo canal. Sin embargo, sí se mantiene como Observer directo porque su reacción ante el evento no es solo "enterarse" — ejecuta lógica de dominio propia (activar el seguimiento post-adopción, actualizar el registro de vacunación), igual que <code>Shelter</code>. El criterio para decidir si una clase debe ser Observer directo es si necesita <strong>ejecutar una acción sobre el sistema</strong>, no solo recibir un aviso; si solo necesita enterarse, basta con el canal de <code>Notification</code> ya existente.</p>
<h2>Diagrama de clases actualizado (Mermaid)</h2>
<img width="2340" height="1385" alt="Proyecto" src="https://github.com/user-attachments/assets/dca54fff-b933-4f29-bab7-c0e6d45d5991" />

<h2>Flujo del evento</h2>
<ol>
<li>Un <code>Adopter</code> confirma una adopción o el <code>Shelter</code> marca una mascota como devuelta → se invoca <code>Pet.updateStatus()</code>.</li>
<li><code>Pet</code> actualiza su estado interno y llama a <code>notifyObservers(eventType)</code>.</li>
<li>Cada observador registrado (<code>Shelter</code>, <code>Veterinarian</code>, <code>NotificationObserver</code>) recibe <code>update(subject, eventType)</code>, identifica que <code>subject</code> es un <code>Pet</code> y reacciona según su propia lógica: <code>Shelter</code> actualiza disponibilidad, <code>Veterinarian</code> activa el seguimiento post-adopción.</li>
<li><code>NotificationObserver</code> arma la <code>Notification</code> correspondiente y la despacha usando la <code>NotificationStrategy</code> configurada (email, SMS o push) a los <code>User</code> interesados — lo cual incluye a <code>Adopter</code>, sin que este necesite ser Observer directo.</li>
</ol>
<h2>Extensiones futuras (no incluidas en esta entrega)</h2>
<p>Al usar interfaces <code>Subject</code>/<code>Observer</code> genéricas (y no una versión atada solo a <code>Pet</code>), el mismo patrón queda listo para aplicarse en otros puntos del sistema sin crear interfaces nuevas — solo hay que implementar <code>Subject</code> en la clase que lo necesite:</p>
<ul>
<li><code>AdoptionRequest</code> como Subject, para notificar directamente cambios de estado de una solicitud.</li>
<li><code>ShelterEvent</code> como Subject, para avisar a usuarios interesados en el calendario de un refugio cuando se crea o modifica un evento.</li>
</ul>
<p>Los observadores existentes (<code>Shelter</code>, <code>Adopter</code>, <code>NotificationObserver</code>, etc.) podrían reutilizarse tal cual, ya que su <code>update(subject, eventType)</code> no depende del tipo concreto de Subject. Se dejan como trabajo futuro para no ampliar el alcance de esta entrega.</p></body></html><!--EndFragment-->
</body>
</html>