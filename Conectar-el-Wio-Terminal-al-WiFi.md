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
* Paso 4: Instalamos la última versión de **`seeed rpcwifi`**, al darle a la opción **Install** nos mencionarán si queremos instalar otras librerías como dependencias. Le damos a **Install All**.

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
## Interacción con la funciones de wifi 

### 🛎️ Ten en cuenta lo siguiente
> Usted puede ir directamente a la sección de **Configuración WIFI AZURE IoT Central** debido a que las secciones de **Escaneo de redes wifi** y **Conexión con red wifi disponible** son partes informativas para que usted tenga en cuenta las funcionalidades de escaneo y conectividad que nos provee **Wio Terminal**.
***

### Escaneo de redes wifi 
* Paso 1: Abrir el **IDE de Arduino** y nos dirigimos a **`File > New sketch`** y pegamos el siguiente código.
```cpp
#include "rpcWiFi.h" // Inclusión de la librería rpcWifi.h

void setup() {
    Serial.begin(115200); // 115200 en baudios.
    while(!Serial); // Espera a que el puerto serial este listo.
    delay(1000); // Buena práctica para que a pesar de que ya haya detectado el puerto serial disponible le añade un segundo adicional para que todo esté estable.

    WiFi.mode(WIFI_STA); // (Importante) La opción de WIFI_STA pone a nuestro dispositivo en modo cliente(modo de estación).
    WiFi.disconnect(); // Esta parte del comando es opcional pero lo sugiero porque se desconecta de otras redes previas que fueron utilizadas.
    delay(100); // Breve espera para que el dispositivo procese la desconexión.

    Serial.println("Configuración inicial lista!");
}

void loop() {
    Serial.println("Iniciando proceso de escaneo");

    // WiFi.scanNetworks inicia el escaneo de las redes y en "n" nos devuelve el total de redes encontradas.
    int n = WiFi.scanNetworks();
    Serial.println("Escaneo Terminado");
    if (n == 0) {
        Serial.println("No se encontraron redes");
    } else {
        Serial.print(n);
        Serial.println(" Redes encontradas");
        for (int i = 0; i < n; ++i) {
            // Nos devuelve el nombres(SSID) y la intesidad de la señal(RSSI) de la red en posición "i"
            Serial.print(i + 1);
            Serial.print(": ");
            Serial.print(WiFi.SSID(i));
            Serial.print(" (");
            Serial.print(WiFi.RSSI(i));
            Serial.print(")");
            Serial.println((WiFi.encryptionType(i) == WIFI_AUTH_OPEN) ? " " : "*"); // Determina si la red está protegida, red sin contraseña(WIFI_AUTH_OPEN) y para redes con contraseña(*)
            delay(10); // Pausa para evitar la saturación del puerto serial
        }
    }
    Serial.println("");

    // Espera 5 segundos antes de repetir el escaneo.
    delay(5000);
}
```

* Paso 2: Luego de pegar el código verificamos que el dispositivo wio terminal esté seleccionado. Una vez esté lista la verificación le hacemos un click a **`Verify > Upload`**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/ec424154-e6aa-4578-957b-e616a9e03de1" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/ec424154-e6aa-4578-957b-e616a9e03de1" 
      width="600"
    >
  </a>
</div>

* Paso 3: Luego nos dirigimos a **Serial Monitor**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/42944181-71ca-4c0c-86a9-1225174aeb32" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/42944181-71ca-4c0c-86a9-1225174aeb32" 
      width="600"
    >
  </a>
</div>

* Paso 4: Verificamos que se muestre lo que generamos con el código que es la obtención de las redes de nuestro entorno.

<div align="center">
  <a href="https://github.com/user-attachments/assets/9d4bac5a-b8b2-49a9-9470-ceb37a5f361e" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/9d4bac5a-b8b2-49a9-9470-ceb37a5f361e" 
      width="600"
    >
  </a>
</div>

## Conexión con red wifi disponible

* Paso 1: Abrir el **IDE de Arduino** y nos dirigimos a **`File > New sketch`** y pegamos el siguiente código.
```python
#include "rpcWiFi.h" // Inclusión de la librería rpcWifi.h

const char* ssid = "nombreDeTuRed";
const char* password =  "contrasenaDetuRed";

void setup() {
    Serial.begin(115200); // 115200 en baudios.
    while(!Serial); // Espera a que el puerto serial este listo.

    WiFi.mode(WIFI_STA); // (Importante) La opción de WIFI_STA pone a nuestro dispositivo en modo cliente(modo de estación).
    WiFi.disconnect(); // Esta parte del comando es opcional pero lo sugiero porque se desconecta de otras redes previas que fueron utilizadas.

    Serial.println("Conexión a WiFi..");
    WiFi.begin(ssid, password);

    // Si la red no recibe el estado de WL_CONNECTED entonces se mantendrá un bucle hasta que se establezca la conexión
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.println("Conexión a WiFi..");
        WiFi.begin(ssid, password);
    }
    Serial.println("Conectado a la red WiFi");
    Serial.print("Dirección IP: ");
    Serial.println (WiFi.localIP()); // Imprime a la dirección IP asignado al dispostivo(wio terminal)
    }

void loop() {

}
```

* Paso 2: Luego de pegar el código verificamos que el dispositivo wio terminal esté seleccionado. Una vez esté lista la verificación le hacemos un click a **`Verify > Upload`**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/ec424154-e6aa-4578-957b-e616a9e03de1" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/ec424154-e6aa-4578-957b-e616a9e03de1" 
      width="600"
    >
  </a>
</div>

* Paso 3: Luego nos dirigimos a **Serial Monitor**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/42944181-71ca-4c0c-86a9-1225174aeb32" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/42944181-71ca-4c0c-86a9-1225174aeb32" 
      width="600"
    >
  </a>
</div>

* Paso 4: Verificamos que se muestre lo que generamos con el código que es la confirmación de la conexión con la red especifica que hicimos la configuración.

<div align="center">
  <a href="https://github.com/user-attachments/assets/2cf847ed-91a3-45b9-8791-a4a65b69fb66" target="_blank">
    <img 
      src="https://github.com/user-attachments/assets/2cf847ed-91a3-45b9-8791-a4a65b69fb66" 
      width="600"
    >
  </a>
</div>


## Configuración WIFI AZURE IoT Central
