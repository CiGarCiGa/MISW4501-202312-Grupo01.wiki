## Descripción

COMO deportista
QUIERO hacer login en la aplicación móvil
PARA poder hacer uso de los servicios de SportApp.

## Criterios de aceptación
* Al abrir la aplicación por primera vez, es obligatorio que aparezca la pantalla de Inicio de sesión.
* El usuario debe estar previamente registrado en la aplicación.
* El input de entrada de la contraseña debe ser secreto, mientras que el del usuario debe visualizarse con normalidad
* Debe visualizarse el logo de SportApp en la pantalla de inicio
* El inicio de sesión debe integrarse con el servicio de cógnito de AWS
* Posterior al inicio de sesión debe redirigir al homepage de la aplicación móvil.
* En caso de error en la autenticación debe mostrarse un diálogo que indique un error: "Usuario o contraseña inválido".
* Esta funcionalidad debe incluir versión inglés y en español

## Actividades
* [ ] Levantar infraestructura necesaria (AWS Cógnito)
* [ ] Integración con herramienta DevOps CI/CD
* [ ] Código base de la aplicación móvil en Kotlin
* [ ] Configuración e integración de la aplicación con AWS Cógnito
* [ ] Configuración del API Gateway AWS
* [ ] Creación de la página y formulario en el frontend
* [ ] Creación de pruebas
* [ ] Creación de pruebas en el backend (si es necesario)

## Prototipo
[Link Figma](https://www.figma.com/proto/Hykt76LJHz4H92dq9iYIYS/SportApp---AppM%C3%B3vil?type=design&scaling=scale-down&page-id=0%3A1&starting-point-node-id=2%3A3&show-proto-sidebar=1&node-id=2-3)<br>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/d59761c5-2135-4dc4-9902-c503842b97e2)<br>
[Link Figma](https://www.figma.com/proto/Hykt76LJHz4H92dq9iYIYS/SportApp---AppM%C3%B3vil?type=design&scaling=scale-down&page-id=0%3A1&starting-point-node-id=2%3A3&show-proto-sidebar=1&node-id=2-22)<br>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/2420c1d3-c915-44fe-8c6e-bf29225dce86)<br>

## Revisión

Criterio | Revisión
-- | --
Independiente | La HU es independiente se centra en el inicio de sesión del usuario; no se necesita tener implementada otra HU.
Negociable | En la HU se puede negociar cómo se presentará la información
Valiosa | La HU es la más importante de la aplicación dado que el objetivo es identificar al usuario y los roles que tiene en la aplicación como deportista, haciendo autenticación y autorización del usuario en la app móvil
Estimable | La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de dos semanas .
Pequeña | La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse.
Testeable | La HU se puede probar fácilmente a partir de un usuario de prueba para ingresar a la aplicación.
