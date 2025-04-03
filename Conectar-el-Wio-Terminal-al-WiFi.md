## Actualización del Seeed SAMD
* Paso 1: Abrir el **IDE de Arduino**.
* Paso 2: Una vez en el IDE de Arduino nos dirigimos a **`Tools > Board > Boards Manager`**.  
* Paso 3: En el buscador de **Boards Manager** escribimos la palabra clave **`wio terminal`**.
* Paso 4: Nos aseguramos de tener la última versión instalada. Le hacemos click a al botón **`select version`** seleccionamos al última versión y le damos a **Install**. 

<div align="center">
  <a href="https://github.com/user-attachments/assets/d5b4be76-9543-485c-a1d9-d1ebd39478f8" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/d5b4be76-9543-485c-a1d9-d1ebd39478f8" 
      width="600"
    >
  </a>
</div>

### 📌 Nota importante
> * Tener la versión final es fundamental debido a que versiones antiguas al core podrían causar errores como **`'rpcWiFi.h' not found`**.

***
## Instalación de bibliotecas
Para tener la conectividad inalámbrica tendremos que instalar las bibliotecas necesarias para la función. 
* Paso 1: Abrir el **IDE de Arduino**.
* Paso 2: Una vez en el IDE de Arduino nos dirigimos a **`Sketch > Include Library > Manage Libraries`**.  
* Paso 3: En el buscador de **Manage Libraries** escribimos la palabra clave **`seeed rpcwifi`**.
* Paso 4: Instalamos la última versión de **`seeed rpcwifi`**, al darle a la opción **Install** nos mencionarán si queremos instalar otras librerías con como dependencias. Le damos a **Install All**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/b4ec07ae-e290-4aee-a404-fe57ff4ace2b" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/9807b000-edef-4f6d-97e1-af9098d6d96d" 
      width="600"
    >
  </a>
</div>

### 📌 Nota importante
> * Tener la versión final de **seeed rpcwifi** es suficiente porque al instalar sus dependencias **`'Seeed Arduino fs - Seeed Arduino sfud - Seeed Arduino rpcUnified - Seeed_Arduino_mbedtls`** tenemos todo lo necesario para hacer las conexiones inalámbricas.

***

### Paso 4
Accede al siguiente link https://github.com/SeeedJP/wioterminal-aziot-example/releases y descarga el archivo **[wioterminal-aziot-example.uf2](https://github.com/SeeedJP/wioterminal-aziot-example/releases/download/0.14/wioterminal-aziot-example.uf2)** de la versión 0.14

### Paso 5

Conecta el dispositivo Wio Terminal al PC con el cable USB y accede al modo bootloader de la siguiente forma:


![image](https://github.com/user-attachments/assets/04e2f0be-9478-4d1e-b63d-7cdf420dcb32)


### Paso 6

Copia el archivo descargado dentro de la unidad de almacenamiento llamada Arduino

![image](https://github.com/user-attachments/assets/742e9246-0f02-4531-93eb-6ba978203370)

