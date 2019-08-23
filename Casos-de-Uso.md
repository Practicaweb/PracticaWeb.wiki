# Casos de uso
La técnica de caso de uso expresa la intención que tiene los actores (usuarios, administrador, etc) al hacer uso del sistema.

El caso de uso debe describir que debe hacer el sistema a desarrollar en su interacción con los actores y no cómo debe hacerlo. Es decir, debe describir sólo comportamiento observable, NO debe centrarse en los aspectos técnicos.
Los diagramas de casos de uso se utilizan para ilustrar los requisitos del sistema al mostrar cómo reacciona a eventos que se producen en su ámbito o en él mismo.

Cada caso de uso se centra en describir cómo alcanzar una única meta o tarea. Los casos de uso pretenden ser herramientas simples para describir el comportamiento del software o de los sistemas. Un caso de uso contiene una descripción textual de todas las maneras que los actores previstos podrían trabajar con el software o el sistema.

Ejemplos de casos de uso:

###  Identificador 
 CU-2
### Nombre
 Usuario que no se registra en la web
### Descripción 
 El usuario puede acceder a todo el contenido de la web
 sin poder interactuar con el foro
### Actores 
 Usuario no registrado
### Precondiciones     --
### Disparadores       --
### Escenario principal 
 El usuario accede a la web y consulta información
### Flujos alternativos 
 -Si el usuario completa el formulario, podrá participar en el foro.
 -Si el usuario intenta interactuar en el foro sin haberse logeado, se le
  redirigirá a ventana de inicio de sesión/registro.
