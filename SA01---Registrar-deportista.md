## Descripción

COMO deportista
QUIERO desde el portal web registrarme (usuario) y contraseña
PARA quedar activo en el sistema.

## Criterios de aceptación
* El portal web debe tener un formulario de registro que permita a los deportistas ingresar la siguiente información: nombre completo, dirección de correo electrónico, nombre de usuario y contraseña.
* La direccion de correo electronico de usuario debe ser único en el sistema, de modo que no se permita el registro de dos deportistas con el mismo nombre de usuario.
* La contraseña debe cumplir con los requisitos de seguridad establecidos por el sistema, como una longitud mínima, la inclusión de caracteres especiales y la combinación de letras mayúsculas y minúsculas.
* El sistema debe verificar que se ingresen todos los campos obligatorios y que el formato de la dirección de correo electrónico sea válido.
* El usuario debe registrarse una única vez. 
* El deportista debe recibir una notificación de registro exitoso en su dirección de correo electrónico proporcionada durante el proceso de registro.
* El sistema debe proporcionar un mensaje de error claro si ocurre algún problema durante el registro, como un nombre de usuario duplicado o una contraseña no válida.
* El portal web debe permitir a los deportistas iniciar sesión usando su nombre de usuario y contraseña registrados previamente.
* El sistema debe mantener la información de registro del deportista de manera confidencial y no compartirla con terceros sin el consentimiento del deportista.
* Esta funcionalidad debe incluir versión inglés y en español

## Actividades
* [x] Levantar infraestructura necesaria (EC2, Aplicación front-end)
* [x] Integración con herramienta DevOps CI/CD
* [x] Código base de la aplicación portal web
* [x] Configuración del API Gateway AWS
* [x] Creación de la página y formulario en el frontend
* [ ] Creación de pruebas en el frontend
* [ ] Creación backend
* [ ] Creación de pruebas en el backend

## Prototipo
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=11-341&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/a406e4c9-92b6-4ad5-8133-afb19b7ad685)<br/>
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=11-392&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/88c74c5a-a469-4d90-b453-3e4c9fa99951)<br/>

# Revisión


Criterio | Revisión
-- | --
Independiente | La HU es independiente se centra en el registro de nuevos usuarios a la aplicación tanto del portalWeb como de la app Móvil; por tanto no se necesita tener implementada otra HU.
Negociable | En la HU se puede negociar cómo se presentará la información
Valiosa | La HU es la más importante de la aplicación dado que el objetivo es poder registrar a un usuario en SportApp como deportista.
Estimable | La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de dos semana.
Pequeña | La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse.
Testeable | La HU se puede probar fácilmente a partir registrando un par de usuarios de manera automàtica.
