# Planteamiento de hackeo de un robot aspirador Roomba
**[Atención, artículo en estado de borrador]** <br><br>
![](http://i.imgur.com/02Y9Tl2.jpg)<br><br>
Llegados a este punto, damos por supuesto que cualquier lector sabe qué es un Roomba. En caso de no ser así, o de no conocer toda la gama de modelos, recomendamos la lectura de este artículo con todos los modelos de Roomba: [robotsalrescate.com/comparativa-roomba/](https://robotsalrescate.com/comparativa-roomba/). <br><br>
Tal y como muestran nuestros compañeros, con un poco de conocimiento electrónico, un módulo bluetooth y algún elemento más han conseguido dotar de una mayor inteligencia a uno de los modelos de iRobot. ¿El fin? Que detecte cuando estamos o no en casa. De este modo si algún día coincide que estamos en casa en las horas que tenemos programada la Roomba para que trabaje ésta no lo hará. Sencillamente para evitar que el ruido del aspirador pueda molestarnos.<br><br>

¿Cómo se consigue? n hack que nos permitirá ganar un mayor control pues podremos gestionar cuando limpiar, que vuelva a la base, movimientos de ruedas, giros, estado de la batería y más, mucho más. Si tenéis una Roomba, ganas de "jugar" con ella y la electrónica se os da bien, estáis a un paso de conseguirlo. <br><br>

Seguimos, con información sacada de SecurityByDefault ([http://www.securitybydefault.com/2011/01/hacking-roomba.html](http://www.securitybydefault.com/2011/01/hacking-roomba.html)):<br><br>

_Para meterle mano a la Roomba via Bluetooth, esto es lo que debéis hacer:_<br><br>

_Enchufar el dispositivo bluetooth a la Roomba. Consejo: sujetad con cinta aislante el cable y el conector, porque dado el movimiento de la roomba, puede sufrir daños. Al principio lo tenía como la foto que se puede ver en el avatar del post._
_En mi caso he utilizado Linux con un adaptador Bluetooth para poder conectarnos al Rootooth.  Mediante hcitool buscamos el nuevo dispositivo Bluetooth y nos apuntamos la MAC._<br><br>
_[root@Carmen ~]#  hcitool scan _
_Scanning ..._
    _00:06:66:ZZ:XX:YY    FireFly-XXYY_

_3.-) Probamos a establecer una conexión mediante "rfcomm" que, una vez hecha la conexión, nos dejará un puerto en /dev/rfcommN al cuál podremos hablar como si de un puerto serie se tratara._

_[root@Carmen ~]# rfcomm connect 2 00:06:66:ZZ:XX:YY_
_Connected /dev/rfcomm2 to 00:06:66:ZZ:XX:YY on channel 1_
_Press CTRL-C for hangup_

_4.-) Lo siguiente es comprobar que el modem que incluye Rootooth funciona correctamente a 115200 bps, para no tener errores en la comunicación. Para ello accedemos mediante "minicom" y comprobamos que todo está correcto:_

_Welcome to minicom 2.00.0_


_OPCIONES: History Buffer, F-key Macros, Search History Buffer, I18n _
_Compilado en Feb 21 2005, 19:32:30._


_Presione CTRL-A Z para obtener ayuda sobre teclas especiales_
                                                   
_CMD                                                _
_?                                                  _
_***Settings***                                     _
_BTA=000666ZZXXYY                                   _
_BTName=FireFly-XXYY_
_Baudrt=115K_
_Parity=None_
_Mode  =Slav_
_Authen=0_
_Encryp=0_
_PinCod=1234_
_Bonded=0_
_Rem=NONE SET_
_END _

_Una vez que conecta, enviamos los caracteres "$$$"(3 símbolos del dólar, sin las comillas) para entrar en modo Comando al modem Bluetooth. Nos contestará con CMD si todo es correcto. Pulsando D y Enter, nos dará la info que se puede ver más arriba. Importante que esté a 115K, y Parity None. Si algo no está como debe, con la tecla H se accede a la ayuda y se configura para que quede así._
_Una vez todo está correcto, pulsamos "---" (tres guiones seguidos, sin comillas) y devolverá END… Ya estamos fuera del modo command. _

_5.-) Después de probar diversos programas (RoombaCom, Roomba-tilt.pl, Roomba Status) rebuscando en Internet, que prometían controlar la Roomba en remoto, y ver que estaban todos obsoletos, decidí buscar documentación actualizada de la API de la Roomba para poder hablarle._

_El documento actualizado para las especificaciones Open Interface de la serie 500 se puede descargar de aquí._

_6.-) Manos a la obra… Bajo estas líneas pongo un script (por supuesto en Perl) que recibe como parámetro "clean" o "dock" y hacen que la roomba se ponga a limpiar o se ponga en modo Dock (o, ir a su base de carga)_

_Incluyo además el código necesario para que cada vez que lo ejecutemos, cree una conexión nueva contra Rootooth, no teniendo que mantener el rfcomm abierto todo el tiempo._

_[root@Carmen tmp]# more /usr/local/bin/roomba.pl _
_#!/usr/bin/perl_

_use IPC::Open2;_

_$port="/dev/rfcomm2"; #el puerto serie a crear. Importante que no esté siendo usado ya_
_my $param=lc ($ARGV[0]); #capturo parámetro introducido y lo paso a minúsculas_
_my $rfcomm="rfcomm connect 2 00:06:66:ZZ:XX:YY"; #comando rfcomm para crear puerto_

_my $value;_

_if ($param eq "clean")_
_{#Si la orden es limpiar_
    _$value=135;    _
_}_
_elsif ($param eq "dock")_
_{#Si la orden es ir a base_
    _$value=143;_
_}_
_else_
_{#El resto no está aceptado_
    _die " [CLEAN|DOCK]\n"; _
_}_

_my $pid=open2 (\*READ,\*WRITE,$rfcomm); #lanzamos por un lado la conexión_

_sleep (10); #Le damos 10 segundos para que se establezca_

_system("stty -F $port 115200 raw -parenb -parodd cs8 -hupcl -cstopb clocal"); #Parámetros necesarios para configuración del puerto_
    
_my $roomba;_
_open $roomba, "+>$port" or die "couldn't open port: $!"; #Abrimos conexión al puerto_
_select $roomba; $| =1;  #Eliminamos lo que hubiera en el buffer en la lectura_
    
_printf $roomba "%c",128;  sleep 0.3;                    # START Necesario cada vez que le demos una orden a Roomba_
_printf $roomba "%c",132;  sleep 1;                    # FULL Tomamos control completo sobre ella_

_printf $roomba "%c",$value;  sleep 1;                    # CLEAN OR DOCK  Ejecutamos lo ordenado_

_kill 9,$pid; #Matamos el proceso de rfcomm_

_exit (0); #bye bye_

_Pero claro, la idea (al menos la mía) es hacer un programa que dependiendo de un montón de factores como qué horario es aceptable para pasar la aspiradora, control de presencia en casa (si estoy en casa, no la pases,… no sabéis el ruido que mete!), etc, etc,… puede ser interesante obtener información sobre los sensores de la misma. En mi caso, me interesa saber: La capacidad máxima de la batería; el modo de carga (esperando, cargando, etc,..), la carga actual de la batería, la temperatura de la batería, y si está conectada al cargador correctamente o no (si está en su base de carga o está dando vueltas por ahí). Para ello, el código se puede ver bajo estas líneas. Importante: en este caso contamos con una conexión rfcomm ya hecha en otro terminal!_

_[root@Carmen tmp]# more roomba_sensors.pl _
_#!/usr/bin/perl_

_$port="/dev/rfcomm2";  #el puerto serie a crear. Importante que no esté siendo usado ya_

_system("stty -F $port 115200 raw -parenb -parodd cs8 -hupcl -cstopb clocal");  #Parámetros necesarios para configuración del puerto_
    
_my $roomba;_

_open $roomba, "+>$port" or die "couldn't open port: $!";_
_select $roomba; $| =1;   #Eliminamos lo que hubiera en el buffer en la lectura_
    
_printf $roomba "%c",128;  sleep 1;                    # START Necesario cada vez que le demos una orden a Roomba_


_printf $roomba "%c%c%c%c%c%c%c",149,5,21,25,26,34,24;  sleep 1; # Roomba requiere el envío del opcode 149 + el número de sensorIDs a solicitar + cada sensorID_

_#Sin embargo, devuelve byte a byte. Con esto perdí muuuucho tiempo porque no lo ví documentado en ningún sitio!!!_
_for ($i=0; $i<7; $i++) _
_{_
    _$k=getc($roomba);_
    _$ok=ord ($k);_
    _print STDOUT "$i $ok\n";_
_}_

_Al ejecutarlo vemos algo como:_

_----------_
_0 2_
_1 1_
_2 108_
_3 10_
_4 136_
_5 2_
_6 40_
_------_

_La primera columna es un contador, sin más y la segunda, el valor del byte devuelto por la Roomba._

_Byte        Explicación_


_0       Estado de carga: 4 significa que está en Waiting (aunque la pongamos en su base, no cargará)_
         _y 2 es Full charge (que lo podemos poner a cargar)_
_1       Byte más significativo de carga actual de batería_
_2       Byte menos significativo de carga actual de batería_
_3       Byte más significativo de capacidad total de batería_
_4       Byte menos significativo de capacidad total de batería_
_5       Presencia de cargador (Fundamentalmente, si está la roomba en su base o no) Si el valor es 0 es_
         _que no (está por ahí limpiando) y 2 es que está en la base_
_6       Temperatura en grados celsius de la batería (Interesante por si queremos monitorizarlo)_


_Los bytes 1 y 2, así como el 3 y 4 indican la carga actual y la capacidad máxima de carga de la batería. El byte más significativo, en mi caso va de 0 a 10 y el menos significativo va de 0 a 255 (lógicamente es lo que cabe en un byte). Cuando se está descargando la batería, los bytes 1 y 2 van disminuyendo y al cargarse aumentando, hasta llegar a 10/136 que es la carga máxima de la batería._