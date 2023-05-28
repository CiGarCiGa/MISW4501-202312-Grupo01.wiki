## Descripción:

COMO deportista
QUIERO desde el portal web registrar mis datos demográficos (país y ciudad de origen, país, ciudad y dirección de residencia, edad, peso, estatura e índice de masa corporal)
PARA que SportApp lleve el control de mi evolución.

## Criterios de aceptación
* El portal web debe tener un formulario de registro que permita al deportista ingresar sus datos demográficos.
* El formulario debe incluir campos obligatorios para el país y ciudad de origen, país, ciudad y dirección de residencia, edad, peso, estatura e índice de masa corporal.
* Una vez que el deportista complete el formulario y lo envíe, los datos demográficos deben ser almacenados en la base de datos de SportApp.
* El deportista debe recibir una notificación de que sus datos demográficos han sido registrados correctamente.
* SportApp debe proporcionar una interfaz de usuario donde el deportista pueda ver y acceder a sus datos demográficos registrados.
* Los datos demográficos del deportista deben ser utilizados por SportApp para llevar un control de su evolución, por ejemplo, para calcular cambios en el índice de masa corporal a lo largo del tiempo.
* Esta funcionalidad debe incluir versión inglés y en español

## Actividades
* [ ] Levantar infraestructura necesaria (EC2, Aplicación front-end y de la aplicación backend)
* [ ] Integración con herramienta DevOps CI/CD
* [ ] Código base de la aplicación portal web
* [ ] Configuración del API Gateway AWS
* [ ] Creación de la página y formulario en el frontend
* [ ] Creación de pruebas en el frontend
* [ ] Creación backend
* [ ] Creación de pruebas en el backend

## Prototipo
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=18-633&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/5d0ee341-9dc4-497f-9d01-f5f687d9f291)<br/>
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=18-686&scaling=scale-down&page-id=0%3A1) <br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/2f5e433e-c2f5-468d-8d5b-a7a549c6293c)<br/>
[Link Figma](https://www.figma.com/proto/BjUh1C1PJ05I0GQo9Ijpbu/PortalWeb---SportApp?type=design&node-id=18-337&scaling=scale-down&page-id=0%3A1)<br/>
![image](https://github.com/CiGarCiGa/MISW4501-202312-Grupo01/assets/26679843/9bb7d77c-e0e9-4e6a-883a-1b5e83e3759e)<br/>


## Revisión

Criterio | Revisión
-- | --
Independiente | La HU es independiente se centra en el reistro de información del deportista; por tanto no se necesita tener implementada otra HU.
Negociable | En la HU se puede negociar cómo se presentará la información
Valiosa | La HU es la más importante de la aplicación dado que el objetivo es registrar información relevante del deportista en la aplicación.
Estimable | La HU puede que sea la que tome más tiempo ya que es la más importante, sin embargo, puede ser desarrollada en el marco de una semana.
Pequeña | La HU está acotada para que sea desarrollada a su totalidad sin afectar a las demás HUs que pueden tomar menos tiempo en desarrollarse.
Testeable | La HU se puede probar fácilmente a partir registrando información del deportista y validando dicha información.

<br class="Apple-interchange-newline">
