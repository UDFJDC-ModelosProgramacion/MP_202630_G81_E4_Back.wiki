<!-- ============================================================ -->
<!-- LANZAMIENTO DEL CICLO 2                                        -->
<!-- ============================================================ -->

<h1>Lanzamiento del ciclo 2</h1>

<p>
  Con base en la reflexión del ciclo 1, el equipo definió quién lidera el
  siguiente ciclo y las reglas de funcionamiento que regirán el trabajo.
</p>

<!-- ============================================================ -->
<!-- LÍDER                                                          -->
<!-- ============================================================ -->

<h2>Líder del equipo</h2>

<p><strong>Sergio Vanegas</strong> será el líder del equipo durante el ciclo 2.</p>

<!-- ============================================================ -->
<!-- REGLAS DE FUNCIONAMIENTO                                       -->
<!-- ============================================================ -->

<h2>Reglas de funcionamiento del equipo</h2>

<!-- Regla 1 -->
<h3>1. Entregas de código con 24 horas de margen</h3>
<p>
  Toda tarea que implique modificar código se termina un día antes de la fecha
  límite, para dejar tiempo de revisión y de corrección de errores.
</p>

<!-- Regla 2 -->
<h3>2. Todo cambio pasa primero por develop</h3>
<p>
  Los cambios se suben a la rama <code>develop</code> mediante un Pull Request
  en GitHub. Solo después de ser revisados llegan a <code>main</code>.
</p>

<!-- Regla 3 -->
<h3>3. Verificar localmente antes de subir</h3>
<p>
  Antes de subir cualquier cambio se ejecuta <code>./mvnw verify</code>. Este
  comando compila el proyecto, corre las pruebas unitarias y ejecuta las
  colecciones de Newman. Es lo más cercano a lo que hará Jenkins, por lo que, si
  pasa sin fallos en local, es muy probable que el build de los demás no se
  rompa.
</p>

<!-- Regla 4 -->
<h3>4. Revisar Sonar y Jenkins después de subir</h3>
<p>
  Quien sube un cambio revisa en un máximo de 24 horas los resultados de Sonar y
  Jenkins asociados a ese cambio. Los errores o issues que aparezcan se corrigen
  en un máximo de 48 horas. Quien rompe algo, lo arregla.
</p>

<!-- Regla 5 -->
<h3>5. Planilla de entregas semanales</h3>
<p>
  Cada semana se registra en una planilla si cada integrante cumplió con su
  entrega a tiempo o no, para que los atrasos no se acumulen sin que nadie los
  vea.
</p>

<!-- Regla 6 -->
<h3>6. Seguimiento ante incumplimientos repetidos</h3>
<p>
  Cuando una persona acumula varias entregas tardías en la planilla, se habla
  con ella para entender la situación y acordar cómo resolverla.
</p>

<!-- Regla 7 -->
<h3>7. Preguntar antes de asumir</h3>
<p>
  Las dudas que puedan afectar el trabajo de otros se resuelven en el canal del
  equipo, no de forma individual.
</p>

<!-- Regla 8 -->
<h3>8. Avisar los cambios que afecten a otros</h3>
<p>
  Si se modifica una entidad, un DTO o una ruta compartida, se avisa al equipo
  antes de subir el cambio, ya que puede afectar las colecciones o pruebas de
  los demás.
</p>