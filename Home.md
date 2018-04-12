# HC05 - Entrar en modo AT 


Realizar las conexiones como en la ilustración:

![](https://github.com/pensactius/ArduinoBT/blob/master/hc05/ATMode/Sesio-71_bb__2.jpg)

Usando el programa a continuación ya entra en modo AT automáticamente. No hace falta pulsar el botón ni hacer más nada.

```C++
#include <SoftwareSerial.h>

SoftwareSerial BT1(10, 11); // RX | TX
void setup()
   { pinMode(8, OUTPUT);        // Al poner en HIGH forzaremos el modo AT
     pinMode(9, OUTPUT);        // cuando se alimente de aqui
     digitalWrite(9, HIGH);
     delay (500) ;              // Espera antes de encender el modulo
     Serial.begin(38400);
     Serial.println("Entrando en modo AT");
     digitalWrite (8, HIGH);    //Enciende el modulo
     Serial.println("Esperando comandos AT:");
     BT1.begin(38400); 
   }

void loop()
   {  if (BT1.available())
            Serial.write(BT1.read());
      if (Serial.available())
            BT1.write(Serial.read());
   }

```

## NOTA
Los módulos en PensActius están configurados a **38400 bps**. Además, la velocidad del **software serial** ha de coincidir con la velocidad **serial usb**.
