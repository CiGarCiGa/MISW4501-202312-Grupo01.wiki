## Descripción

COMO deportista
QUIERO hacer login en el portal Web
PARA poder hacer uso de los servicios de SportApp.

## Criterios de aceptación
* Para acceder a los servicios de SportApp, es obligatorio que aparezca la pantalla de Inicio de sesión.
* El usuario debe estar previamente registrado en la aplicación.
* El input de entrada de la contraseña debe ser secreto, mientras que el del usuario debe visualizarse con normalidad
* Debe visualizarse el logo de SportApp en la pantalla de inicio
* El inicio de sesión debe integrarse con el servicio de cógnito de AWS
* Posterior al inicio de sesión debe redirigir al homepage del Portal Web.
* En caso de error en la autenticación debe mostrarse un diálogo que indique que el error "Usuario o contraseña inválido".
* Esta funcionalidad debe incluir versión inglés y en español

### Actividades
* [ ] Código base de la aplicación del portal Web en Angular
* [ ] Configuración e integración de la aplicación con AWS Cógnito
* [ ] Configuración del API Gateway AWS
* [ ] Creación de la página y formulario en el frontend
* [ ] Creación de pruebas e2e
* [ ] Creación de pruebas en el backend (si es necesario)

## Prototipo
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=11-87&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/7ef4fbf9-7981-4549-a6f6-bc2a054363a0)<br/>
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=11-142&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/b790d583-7fdb-4708-9d02-d20c99563861)<br/>
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=11-210&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/fe984b6e-a1a4-4e4c-b43c-721e4cbe0bdf)<br/>


## Revisión

Criterio | Revisión
-- | --
Independiente | La HU es independiente se centra en el inicio de sesión del usuario; no se necesita tener implementada otra HU.
Negociable | En la HU se puede negociar cómo se presentará la información
Valiosa | La HU es la más importante de la aplicación dado que el objetivo es identificar al usuario y los roles que tiene en la aplicación como deportista, haciendo autenticación y autorización del usuario en lel portal Web
Estimable | La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de dos semanas .
Pequeña | La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse.
Testeable | La HU se puede probar fácilmente a partir de un usuario de prueba para ingresar a la aplicación.