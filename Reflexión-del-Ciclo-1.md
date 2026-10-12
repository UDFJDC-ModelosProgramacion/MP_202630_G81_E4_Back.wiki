<!-- ============================================================ -->
<!-- REFLEXIÓN DEL CICLO 1                                          -->
<!-- ============================================================ -->

<h1>Reflexión del ciclo 1</h1>

<p>
  Balance colaborativo del trabajo realizado en el ciclo 1: qué funcionó bien,
  qué problemas se detectaron y qué acciones se tomarán para mejorar el proceso
  y el producto.
</p>

<!-- ============================================================ -->
<!-- LO QUE FUNCIONÓ BIEN                                           -->
<!-- ============================================================ -->

<h2>Qué funcionó bien</h2>

<ul>
  <li>
    <strong>Base común de trabajo:</strong> el diagrama UML y la metodología del
    wiki permitieron que cada recurso siguiera una estructura parecida de
    entidades, services y pruebas.
  </li>
  <li>
    <strong>Colecciones de Postman autocontenidas:</strong> cada colección
    prepara sus propios datos y no depende de las de otros recursos.
  </li>
  <li>
    <strong>Coordinación puntual entre integrantes:</strong> cuando un recurso
    dependía de otro (nombres de variables, rutas) se acordaron los detalles
    para que las pruebas funcionaran.
  </li>
  <li>
    <strong>Errores de integración resueltos con evidencia:</strong> los
    problemas se encontraron con Newman y se resolvieron a partir de los
    mensajes de error, no por intuición.
  </li>
</ul>

<!-- ============================================================ -->
<!-- LO QUE SALIÓ MAL Y ACCIONES                                    -->
<!-- ============================================================ -->

<h2>Qué salió mal y qué se hará al respecto</h2>

<table>
  <thead>
    <tr>
      <th>Problema detectado</th>
      <th>Acción concreta</th>
      <th>Responsable</th>
      <th>Plazo</th>
    </tr>
  </thead>
  <tbody>
    <!-- Problema 1 -->
    <tr>
      <td>
        <strong>Se asumían cosas al hacer cada parte.</strong>
        Cada integrante tomaba decisiones por su cuenta sin preguntar al grupo,
        y eso terminaba generando más problemas.
      </td>
      <td>
        Ante cualquier duda o supuesto que afecte a otros, se pregunta en el
        canal del equipo antes de implementarlo.
      </td>
      <td>Todo el equipo</td>
      <td>Desde el ciclo 2</td>
    </tr>
    <!-- Problema 2 -->
    <tr>
      <td>
        <strong>Falta de estandarización.</strong>
        Excepciones, rutas y estilo de código distintos entre recursos.
      </td>
      <td>
        Acordar y documentar una convención única, y revisar los Pull Requests
        contra ella.
      </td>
      <td>Todo el equipo, con coordinación del líder</td>
      <td>[fecha]</td>
    </tr>
    <!-- Problema 3 -->
    <tr>
      <td>
        <strong>Issues de Sonar acumulados.</strong>
        No se revisaban al subir los cambios y fueron creciendo.
      </td>
      <td>
        Limpiar los pendientes de cada recurso y, de ahora en adelante, revisar
        Sonar después de cada cambio.
      </td>
      <td>Cada integrante, sobre sus propias entidades</td>
      <td>Limpieza: [fecha]. Revisión: según las reglas del ciclo 2</td>
    </tr>
  </tbody>
</table>