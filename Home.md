Welcome to the Custom-Tasmota-TEST-Github wiki!

Hello again :),

I have found a solution, and for me is it working... A little bit quick and dirty, you have to do a hardcoding for the names, and at the Moment i have done it only for the DS18 Sensors, still working for DHT support, and i think finally i will make a config file, or when i have more Time to learn about the code language and the Projekt itself, maybe a Command solution...  I will put it to Github... when i know how to do that...

I post here the prinzipal changes, it is not very much, but i spend a couple of time to finger out how everything works together...

1. For the DS18XX Sensor change in xsns_05_ds18x20 at codenumber 507:

#ifdef USE_WEBSERVER
      } else {
        if (0 == i) {
          WSContentSend_PD(HTTP_SNS_TEMP_USER, PSTR("USERNAME1"), temperature, TempUnit());   // HTTP_SNS_TEMP_USER is without show "Temperatur in WebUi show the second Change
        }
        else if (1 == i) {
            WSContentSend_PD(HTTP_SNS_TEMP, PSTR("USERNAME1"), temperature, TempUnit());
            }
        else if (2 == i) {
            WSContentSend_PD(HTTP_SNS_TEMP, PSTR("USERNAME1"), temperature, TempUnit());
            }
        else if (3 == i) {
            WSContentSend_PD(HTTP_SNS_TEMP, PSTR("USERNAME1"), temperature, TempUnit());
            }
        else {
            WSContentSend_PD(HTTP_SNS_TEMP, ds18x20_types, temperature, TempUnit());
            }
       
#endif  



2. Change in i18n.h at codenumber 732 



// xdrv_02_webserver.ino
#ifdef USE_WEBSERVER
// {s} = <tr><th>, {m} = </th><td>, {e} = </td></tr>

const char HTTP_SNS_TEMP[]          PROGMEM = "{s}%s "  "</th><th>"   D_TEMPERATURE         "{m}%s " D_UNIT_DEGREE            "%c{e}"; // Whit automatic Temperature shown, ("</th><th>" ) is only for "formatierung" :)
const char HTTP_SNS_TEMP_USER[]     PROGMEM = "{s}%s "                        "{m}%s " D_UNIT_DEGREE            "%c{e}";   // Shows only the Username


The Result is on the Picture.

I will do that for DHT and a few other Sensors i use, and you can get the stuff on Github: https://github.com/dieckfr/Custom-Tasmota-TEST-Github

Maybe take a while, as this time i dont know how to take the stuff to github the best way. 

Every Comment is welcome :) 

[User UI](https://www.dropbox.com/s/nly82ib3s1pjsz5/Bildschirmfoto%202020-07-20%20um%2000.46.21.png?dl=0)
