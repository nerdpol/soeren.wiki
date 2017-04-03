struct control_sensor_struct{
  uint16_t pres;
  uint16_t acc[3];
  uint16_t mag[3];
  uint16_t gyr[3];
  float temp;
  float amp;
  float volt; 
};

typedef control_sensor_struct flightcontrol_sensors_t;

flightcontrol_sensors_t flightcontrol_sensors;
   
Adafruit_BMP085_Unified bmp = Adafruit_BMP085_Unified(10085);

Zugehörige Setup Funktionen
  setup_pres_temp();  
    ina219.begin(); //setup_volt_amp
    setup_9axis(); 

Zugehörige update Funktionen:
update_pres_temp();
update_volt_amp();
update_gyr_acc();
update_mag();