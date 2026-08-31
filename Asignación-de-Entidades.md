<html>
<body>

Integrante | Entidades
-- | --
Andersson Marín| Pet, MedicalHistory, PetEvent
Sergio Vanegas| Review, Shelter, Notification
Hugo Gómez| ShelterEvent, Adopter, FollowUp
Juan David Parrado| Veterinarian, Adoption, AdoptionRequest
Sebastian Candia| TrialRequest, Return, Message

<p><strong>Nota sobre <code>User</code>:</strong> no se asigna como entidad JPA independiente — se implementa como <code>@MappedSuperclass</code>, y su implementación queda a cargo de quien primero desarrolle una clase que herede de ella (<code>Adopter</code> o <code>Veterinarian</code>).</p>
<p><strong>Nota sobre las clases de patrones:</strong> <code>Observer</code>/<code>Subject</code>, <code>NotificationObserver</code>, <code>NotificationStrategy</code> (y sus variantes), y <code>CompatibilityStrategy</code> (y sus variantes) no son entidades de persistencia, por lo que no se asignan en esta tabla. Quedan como trabajo transversal a cargo de quien implemente la clase que los usa directamente (ej. <code>Pet</code> implementa <code>Subject</code>; <code>Notification</code> usa <code>NotificationStrategy</code>).</p>
</body>
</html>