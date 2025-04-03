### IoT Central
Para mostrar las gráficas de los datos recopilados por nuestro dispositivo, haremos uso de Microsoft Azure, una plataforma para computación en la nube. En particular, nos centraremos en el servicio **Azure IoT Central**. Este servicio nos permitirá tener una conexión rápida y eficiente entre nuestro dispositivo IoT y la nube. Además, nos brinda la capacidad de tener una administración centralizada de cada dispositivo conectado, por lo que se facilita la configuración de cada dispositivo y también la visualización y recopilación de datos en tiempo real. Para configurar IoT Central seguir los siguientes pasos:
### Paso 1
Accede al siguiente link:  https://apps.azureiotcentral.com/build y logueate con tu cuenta de Microsoft
### Paso 2
Seleccionar **Crear aplicación**

![image](https://github.com/user-attachments/assets/e9b82a4e-1582-40c9-9459-2095affd862e)

### Paso 3
Ingresa el nombre de la aplicación y elige un plan de precios. Al finalizar selecciona **Crear**

![image](https://github.com/user-attachments/assets/44235ea0-ba59-47b4-bac1-1b9c3b67b536)


### Paso 4
Accede al siguiente link https://github.com/SeeedJP/wioterminal-aziot-example/releases y descarga el archivo **[wioterminal-aziot-example.uf2](https://github.com/SeeedJP/wioterminal-aziot-example/releases/download/0.14/wioterminal-aziot-example.uf2)** de la versión 0.14

### Paso 5

Conecta el dispositivo Wio Terminal al PC con el cable USB y accede al modo bootloader de la siguiente forma:


![image](https://github.com/user-attachments/assets/04e2f0be-9478-4d1e-b63d-7cdf420dcb32)


### Paso 6

Copia el archivo descargado dentro de la unidad de almacenamiento llamada Arduino

![image](https://github.com/user-attachments/assets/742e9246-0f02-4531-93eb-6ba978203370)

### Paso 7
Dentro de la pestaña **permisos**, seleccionar **Grupos de conexión de dispositivos** y selecciona SAS-IoT-Devices

![image](https://github.com/user-attachments/assets/147911db-14f8-40dd-b9cc-42ed8091080d)

### Paso 8
Copia la **clave principal** y el **Ámbito de ID** y procede con la [configuración del WiFi](https://github.com/AdrianLopez012/iot_maceta/wiki/Conectar-el-Wio-Terminal-al-WiFi)
