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

