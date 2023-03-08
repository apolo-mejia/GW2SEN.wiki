<h1>OVERVIEW</h1>
Communication between ESP32's, using ESP-NOW.<br>
<h2>JUSTIFICATION</h2>
<p>As in many companies it is difficult to obtain access to a WiFi network, although a possibility of install a self owned network it could incurs in a new hardware installation and maintenance.</p>
<h1>Considerations</h1>
<p> We use a ESP-NOW, to solve the problem of communications as with this protocol, NO routers are needed</p>
<h2>ROLES</h2>
<h3>CAJA_SERVER </h3>
<p> FALTA !!! y tiene su propio repo (hace Link!!!)</p>
<h3>GATEWAY - ESP32</h3>
<p>An ESP32 connected to a Computer via USB, via this interface peripheral an API request the measures from sensors. The code gateway should upload to this ESP32.</p>
<h3>SENSOR</h3>
<p>An ESP32 located in sensors is controlling the peripherals used for data acquisition, this data is store fist in the internal memory and then transmitted to GATEWAY - ESP32, in order to accomplish the requests made by Computer </p>
<h1>Operation</h1>
<p>Note that in this protocol does not exits something like MASTER-SLAVE roles, any rol mentioned do not escape of the inner scope.</p>
<h2>Pier using</h2>
<h3>Call back Functions</h3>
<h3>Others functions</h3>
<h3>Data Structures</h3>
<p>As the ESP-NOW protocol uses a payload up to a 250-byte, data structures are limited to this size. Therefore, if you need to modify  this structure make a payload test before implement it. All data structures used to interchange data should have global scope.</p>
<h4>Message response</h4>
typedef struct struct_message { <br>
´´´byte mac[6];           // Sender's MAC´´´
>   byte s2write;          // bandera de estados
>   int variable;      // que variables vamos a afectar
>   int tsample, nsamples;  // tiempoapertuta y numero de muestras
>   int pos[2];         // en que posiciones¿afectar?
>   float datos[50];    // en si los datos
} struct_message;

