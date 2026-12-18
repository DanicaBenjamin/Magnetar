# MAGNETAR

MAGNETAR is a physical early-warning prototype designed to monitor solar space weather alongside ground-level magnetic perturbations measured by an onboard Hall-effect magnetometer.

When an interplanetary shockwave or Coronal Mass Ejection (CME) hits Earth, magnetic reconnection funnels energetic solar particles into the magnetosphere, triggering geomagnetic storms and inducing hazardous Ground-Induced Currents in power grids.


## Hardware Configuration (Arduino UNO R4 WiFi)

 Components:
**Microcontroller** Arduino UNO R4 WiFi (Renesas RA4M1 @ 48MHz) - Real-time sensor acquisition & alert synthesis <br>
**Hall-Effect Sensor** - Measures local magnetic field deviation <br>
**16×2 I2C LCD** -  Physical real-time alert text display <br>
**Alert RGB LED** - Threat level status illumination <br>
**Piezo Buzzer** - Acoustic warning & pulse tone <br>
**Replay Button** -  Physical trigger to start/stop 60s storm simulation <br> 
**USB Serial** - Real-time machine-readable telemetry link <br> 
