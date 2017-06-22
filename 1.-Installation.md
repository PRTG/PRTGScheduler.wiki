# Setting up the environment
1. Download the latest PHP for Windows: PHP 7.1.6 x64 / x86
2. Install it to C:\PHP or anywhere you like it.
3. Rename the php.ini-production to php.ini and uncomment the line extension=php_intl.dll *
4. Download the latest PRTG Scheduler release from GitHub and place it in _C:\PHP\app_
5. Place the PRTG-Scheduler.ps1 in _C:\Program Files (x86)\PRTG Network Monitor\Custom Sensors\EXEXML_

If you modified the PHP installation path, please open the script and modify the $phpPath variable.

# Configuring PRTG
1. Create at new user prtgscheduler and set its timezone to UTC (important!)
2. Create a new EXE/Script (Advanced) sensor on the local probe device and select the PRTG-Scheduler.ps1 - no parameters necessary.
3. Now we need to configure the actual PRTG Scheduler via _<php>\application\config\application.php_:
   1. **prtg_protocol** The protocol used by your PRTG server - http or https
   2. **prtg_server** The DNS name or IP of your PRTG server, e.g. prtg.acme.com
   3. **prtg_port** The port your PRTG webinterface is using
   4. **prtg_sensor_id** The ID of the sensor you just created in PRTG
   5. **prtg_user** prtgscheduler
   6. **prtg_passhash** the passhash of the prtgscheduler user
   7. **default_timezone** Set it to a timezone of your preference, use the IANA format.
   8. **weekstart** Defines when the working week starts. Can be MO, TU, WE, TH, FR, SA, or SU
   9. **preferred_language** Defines the language of report and sensor channel / messages. Can be en, de, fr, es, it, ne, 
or jap
   10. **on_demand_threshold** Only set maintenance windows if they're closer than this (in minutes).
# Remarks
- PowerShell scripts must work as EXE/Script Sensors in PRTG
- PRTG server must be able to access https://ajax.googleapis.com/ for jQuery