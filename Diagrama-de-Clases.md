El siguiente diagrama de clases representa la estructura fundamental del sistema SistemaCitas, diseñado para gestionar la programación y administración de citas médicas. Este diagrama muestra la relación entre las distintas clases que componen el sistema, así como sus atributos y métodos principales.

La clase principal, SistemaCitas, coordina la interacción entre las diferentes entidades del sistema:

* **Administrador**: Gestiona el acceso al sistema mediante el método ValidarAcceso(), utilizando atributos como el usuario y la contraseña.

* **Doctor y Paciente**: Representan a los participantes clave en las citas. Ambas clases contienen atributos identificadores y datos personales básicos, y proporcionan métodos getters y setters para acceder o modificar esta información.

* **Cita**: Es la clase central del sistema, ya que vincula a un doctor con un paciente en una fecha y hora determinada. Sus métodos permiten asociar correctamente a ambas partes y acceder a los detalles de la cita.

* **ArchivoCSV**: Representa la funcionalidad relacionada con el almacenamiento o la carga de información desde archivos .csv, lo que sugiere una forma de persistencia simple para los datos del sistema.

Este diagrama permite visualizar claramente cómo se organiza el modelo de clases del sistema, qué responsabilidades tiene cada clase y cómo se relacionan entre sí. Es una herramienta útil para el diseño, la implementación y el mantenimiento del sistema.

Para más información, contacta al application owner, Michel Arellano.