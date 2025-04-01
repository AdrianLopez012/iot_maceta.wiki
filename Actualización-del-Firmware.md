Si estás usando un dispositivo Wi Terminal por primera vez, es necesario borrar el firmware inicial y actualizar a la última versión. Para ello, se usará la herramienta ambd_flash_tool la cual se encargará de realizar todo este proceso. Si eres usuario de Windows, sigue los siguientes pasos:
## Paso 1:  Eliminar el firmware de fábrica 
Ejecute los siguientes comandos dentro de Windows PowerShell

`cd ~ `

`git clone https://github.com/Seeed-Studio/ambd_flash_tool`

`cd ambd_flash_tool`

Luego, conecta el dispositivo Wio Terminal al PC y enciéndelo. Finalmente, ejecuta el siguiente comando:

`.\ambd_flash_tool.exe erase`

## Paso 2:  Actualizar el firmware 
Dentro del directorio ambd_flash_tool:

`.\ambd_flash_tool.exe flash`

## Paso 3: Comprobar la última versión 
Desde Arduino, podemos usar el siguiente código para validar que se ha actualizado a la última versión correctamente:

```
#include "rpcWiFi.h"
#include <erpc/erpc_port.h>
 
void setup() {
    Serial.begin(115200);
    while(!Serial); 
    char* version = rpc_system_version();
    Serial.print("RTL8720 Firmware Version: ");
    Serial.println(version);
    erpc_free(version);
}
 
void loop() {
}
```

