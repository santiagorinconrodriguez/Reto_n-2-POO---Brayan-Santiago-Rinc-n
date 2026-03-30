## Reto n° 2
### Nombre: Brayan Santiago Rincón Rodríguez
### Curso: Programación Orientada a Objetos

- Elija un problema de la vida real (sistema de gestión de biblioteca, negocio de compra-venta, automóvil, etc) que se pueda modelar a través de objetos y clases. Plantee las relaciones de clases, composiciones, propiedades y comportamientos del sistema en uno mas diagramas tipo UML.

### Sistema de Gestión Académica en una universidad:

Como problema, se escogió un sistema de gestión académica, el cual permitirá administrar los programas curriculares, estudiantes, profesores, salones, asignaturas, matrículas (de las asignaturas), los grupos y sus respectivos salones. 

El sistema trata de modelar la estructura académica de un programa y la inscripción de asignaturas del estudiantes, asignándole; un salón, un profesor y un grupo.

## Diagrama utilizado:

``` mermaid 

classDiagram

class ProgramaCurricular {
  + codigo_programa
  + nombre_programa
  + facultad_programa
  + calcular_promedio_general()
  + agregar_asignatura()
  + cancelar_asignatura()
  + listar_estudiantes()
}

class Estudiante {
  + nombre
  + cedula
  + correo_institucional
  + estado
  + matricular_grupo()
  + cancelar_matricula()
  + aplazar_semestre()
  + consultar_historial()
}

class Asignatura {
  + codigo_asignatura
  + nombre
  + creditos
  + horario
  + agregar_estudiante()
  + ver_cupos()
  + consultar_grupos()
}

class Grupo {
  + numero_grupo
  + cupo_maximo
  + horario
  + asignar_profesor()
  + asignar_salon()
  + consultar_disponibilidad()
}

class MatriculaDeAsignatura {
  + semestre
  + fecha_inscripcion
  + estado
  + registrar_matricula()
  + cancelar_matricula()
}

class Salon {
  + numero_salon
  + edificio
  + capacidad_maxima
  + consultar_disponibilidad()
  + listar_profesores()
  + solicitar_para_evento()
}

class Profesor {
  + codigoProfesor
  + nombre
  + especialidad
  + dictar_grupo()
  + dar_notas()
}


ProgramaCurricular "1" *-- "1..*" Asignatura
ProgramaCurricular "1" --> "0..*" Estudiante
Asignatura "1" *-- "1..*" Grupo

Estudiante "1" --> "0..*" MatriculaDeAsignatura
Grupo "1" --> "0..*" MatriculaDeAsignatura

Profesor "1" --> "0..*" Grupo
Salon "0..*" --> "1" Grupo



```

Cabe recalcar que se modeló el sistema, con las respectivas relaciones de clase y notaciones de multiplicidad brindadas en los links del repositorio de la clase 5.

## Flujo general del sistema:

# programa curricular y asignatura

- Un programa curricular tiene una o muchas asignatura, Cada asignatura tiene un programa curricular.

- Para los dos, podemos establecer una relación de composición, ya que si el programa desaparece, sus asignaturas también.

# Programa curricular y estudiante

- Un programa curricular puede tener cero o muchos estudiantes, cada estudiante pertenece a un programa.

- Se puede establecer una relación de asociación, ya que el estudiante no deja de existir si el programa desaparece.

# Asignatura y grupo

- Cada grupo pertenece a una sola asignatura, una asignatura tiene uno o varios grupos.

- Se puede establecer una relación de composición porque un grupo no puede existir sin una asignatura base.

# Estudiante y matrícula de asignatura

- Un estudiante puede tener cero o muchas matrículas, cada matrícula pertenece a un estudiante

-  Existe una relación de asociación porque la matrícula es un registro, no una parte estructural del estudiante

# Grupo y matrícula de asignatura

- un grupo puede tener cero o muchas matrículas de asignatura, cada matrícula de asignatura corresponde a un solo grupo.

- Hay relación de asociación porque la matrícula es un registro de inscripción, no parte estructural del grupo.

# Profesor y grupo

- Cada grupo tiene un profesor, un profesor puede dictar a cero o muchos grupos.

- Se puede decir que su relación es de asociación porque el profesor no depende estructuralmente del grupo.

# Grupo y salón

- Cada salón puede tener 0 o muchos grupos, cada grupo tiene un salón

- Su relación es de asociación porque el salón es una entidad física independiente.

### Nombre: Brayan Santiago Rincón Rodríguez
### Curso: Programación de computadores
