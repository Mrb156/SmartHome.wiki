# Fejlesztői dokumentáció SmartHome applikációhoz

## Technológia és általános leírás

Az applikáció Android rendszerre készül, mivel iOS fejlesztésre nincs lehetőségünk. Ettől függetlenül Flutter keretrendszert használtam, mely egy neutral technológia.  
Flutter a Google fejlesztése, ebből kifolyólag remekül együtt tud működni az adatbázissal, a Firebase-zel, mely szintén a Google-é (ld. később). Nagyon részletesen nem szeretnék kitérni, hogy hogyan épül fel egy alkalmazás, de ami lényeges a projekt szempontjából, az mindenképp leírásra kerül. Emellett a forráskód is commentelve van a megfelelő helyeken.  
Flutter-ben minden elem egy un. widget. Erre a szóra többször is fogok hivatkozni a leírás során.

## Alkalmazás felépítése
Ebben a részben egy rövid bemutatást tartok a szoftver felépítéséről. Erről részletesen a felhasználói dokumentációban lesz szó.
Az alkalmazás megnyitása után a főoldalon megjelnnek az eddigi biztonsági riasztások egy listában. Itt megjelnik még egy kapcsoló, mellyel ki lehet kapcsolni a rendszert, ha szeretnénk. Az un. *bottom navigation bar*-on találhatók a vezérlő oldalak. Baloldalon a **Color Picker**, középen van a **Főoldal**, jobb oldalon pedig a **Heating**, vagyis a termosztát.  
A **Color Picker** oldalon található egy color picker, mellyen szín állítható, egy fényerőszabályzó csúszka, valamint egy gomb, mellyel kikapcsolható, illetve bekapcsolható a LED csík.  
A **Heating** oldalon egy hőmérsékletszabályzó, és a jelenlegi hőmérséklet látható.

## Forráskód struktúrája, és kódleírás
A *lib* mappában találhatóak a fájlok, és mappák, amik nekünk szükségesek. Ezeket fogom felsorolni elérési útjuk szerint.  
Az egyik legfontosabb fájl a projektben a *pubspec.yaml*. Ez tartalmazza az összes külső beimportálandó könyvtárakat, melyeket az app igénybe vesz. Ez a projekt mappájában, kívül található.
#### pubspec.yaml
Most csak azokat a könyvtárakat jelenítem meg, melyek nem automatikusan, a projekt létrehozásakor kerülnek bele a fájlba, hanem manuálisan kell beírni őket. A nevük mellett a verziók láthatók. Ezek beimportálása a megfelelő fájlba, mindig a fájl legtetején történjen meg!
```
  cupertino_icons: ^1.0.2
  cloud_firestore: ^3.1.4
  flutter_colorpicker: ^1.0.2
  firebase_database: ^8.2.0
  firebase_core: ^1.8.0
  sleek_circular_slider: ^2.0.1
  flutter_local_notifications: ^9.0.2
  rxdart: ^0.27.1
  firebase_messaging: ^11.2.3
  firebase_analytics: ^9.0.3
  google_fonts: ^2.1.0
  tabnavigator: ^1.0.0
  intl: ^0.17.0
```

### /lib/objects
Itt található fájlok tartalmazzák azokat az objektumokat, melyek megjelennek az alkalmazás oldalain. _buttons.dart_-ban vannak a gombok, _cards.dart_-ban pedig a kártyák, de főleg csak a biztonsági értések kártyája.

#### buttons.dart
Ez a gomb vezérli a ki-bekapcsolását egy-egy elemnek. A **TurnOnOffButton** egy un. _StatefulWidget_. Kétféle widget-féle létezik, egyik az előbb említett. A másik a _StatelessWidget_. Utóbb nem képes változni futás során. Ennél az eleménél azért van szükség az elsőre, mert attól függően, hogy az adott vezérlés be-, vagy ki van kapcsolva, más felirat, illetve más ikon jelenik meg a gombon. Paraméterként a függvényt, a kikapcsolt, és a bekapcsolt ikonokat, valamint a kapcsolat állását várja. Ezeket minde kötelező megadni, ezáltal elkerülhető, hogy a kód abnormálisan fusson le.
``` 
class TurnOnOffButton extends StatefulWidget {
  Function onPressed;
  bool iconIsOn = true;
  Icon iconOn;
  Icon iconOff;
  TurnOnOffButton(
      {Key? key,
      required this.iconOn,
      required this.iconOff,
      required this.onPressed,
      required this.iconIsOn})
      : super(key: key);

  @override
  State<TurnOnOffButton> createState() => _TurnOnOffButtonState();
}

class _TurnOnOffButtonState extends State<TurnOnOffButton> {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton.icon(
        onPressed: () {
          setState(() {
            widget.iconIsOn = !widget.iconIsOn;
          });
          widget.onPressed();
        },
        icon: widget.iconIsOn ? widget.iconOn : widget.iconOff,
        label: Text(widget.iconIsOn ? 'On' : 'Off'));
  }
}
```  
Ez a gomb az, amelyik elküldi az adatokat az adatbázisba a LED csík beállításához. Paraméterként egy függvényt vár el, melyet kötelező megadni, ez akár egy üres függvény is lehet a futó kódon belül.
```
class SendButton extends StatelessWidget {
  final Function onPressed;
  const SendButton({Key? key, required this.onPressed}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => onPressed(),
      child: const Text('Set color'),
    );
  }
}
```  
#### cards.dart
Ebben van a biztonsági értesítéseket megjelenítő kártya kódja.
```
class AlertCard extends StatefulWidget {
  String date;
  AlertCard({Key? key, required this.date}) : super(key: key);

  @override
  _AlertCardState createState() => _AlertCardState();
}

class _AlertCardState extends State<AlertCard> {
  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(20),
        child: Text(widget.date),
      ),
    );
  }
}
```
### /lib/services
A services mappa tartalmazza főleg azokat a fájlokat, és függvényeket, melyek az adatbázis elérésével, és azzal való kapcsolattartásával foglalkoznak. Az adatbázis működéséről, és struktúrájáról egy másik dokumentációban lesz szó. Itt csupán a függvények működését és logikáját magyarázom. Röviden, az adatbázis egy _noSQL_ adatbázis, amiben elérési utakat használunk az objektumok eléréséhez.  
A függvények egy osztályban vannak összegyűjtve, amely csak formaság, és az átláthatóság miatt van, mivel nincsenek kihasználva előnyei.

#### realtimeDatabaseService.dart
Szükséges importálni a megfelelő package-t ahhoz, hogy tudjuk használni a Firebase által nyújtott függvényeket.
```
import 'package:firebase_database/firebase_database.dart';
```
Elsőkörben inicializálni kell egy "referenciát", amely eléri az adatbázis API-ját, ezt el kell tárolni egy változóban, és arra kell hivatkozni elérési úttal.
```
final databaseReference = FirebaseDatabase.instance.reference();
```  
Minden függvény egy un. _Future_, amely lényegében egy aszinkron metódus. Ennek lényege, hogy a kód addig nem folytatódik, ameddig egy megadott sor be nem fejeződik véglegesen.  
Ez a metódus állítja ba a színeket az adatbázisban a LED csíkhoz.
```
  Future updateColor(int _red, int _green, int _blue) async {
    return await databaseReference
        .child("Control/LED control/Colors")
        .update({'Red': _red, 'Green': _green, 'Blue': _blue});
  }
```  
Ezzel elérjük az adatbázist, és a megfelelő értéket beírjuk a _Brightness_ változóhoz.
```
  Future updateBrightness(int br) async {
    return await databaseReference
        .child("Control/LED control")
        .update({'Brightness': br});
  }
```  
Az első függvény lekérdezi a fényerőt, és beírja egy változóba. A második ezt használja fel, hogy megállapítsa, hogy a LED be van-e kapcsolva, vagy nem.
```
  int? br;
  Future getBrightness() async {
    await databaseReference
        .child('Control/LED control/Brightness')
        .once()
        .then((DataSnapshot snapshot) {
      br = snapshot.value;
    });
  }

  Future turnLightOnOff() async {
    await getBrightness();
    if (br! != 0) {
      return await databaseReference
          .child("Control/LED control")
          .update({'Brightness': 0});
    } else if (br! == 0) {
      return await databaseReference
          .child("Control/LED control")
          .update({'Brightness': 100});
    }
  }
```  
Lekérdezzük azt, hogy a biztonsági rendszer be van-e kapcsolva, és ha nem, akkor kikapcsoljuk. Ezt használja a bekapcsoló gomb.
```
  bool? secState;
  Future checkSecState() async {
    await databaseReference
        .child('Control/Security/On')
        .once()
        .then((DataSnapshot snapshot) {
      secState = snapshot.value;
    });
  }

  Future turnSecOnOff() async {
    await checkSecState();
    await databaseReference
        .child('Control/Security/')
        .update({'On': !secState!});
  }
```  
Ez frissíti a kívánt hőmérsékletet a termosztáthoz az adatbázisban. Valamint a termosztát ki-bekapcsolásához a függvényt is itt látjuk. Minden esetben le kell ellenőrizni, hogy a termosztát bekapcsolt állapotban van-e. Erre szolgál a harmadik függvény.
```
  Future updateTemp(double temp) async {
    await databaseReference.child('Control/Heating/').update({'Temp': temp});
  }
  Future turnTempOnOff() async {
    await checkTempState();
    await databaseReference
        .child('Control/Heating/')
        .update({'On': !tempStateBool!});
  }
  bool? tempStateBool;
  Future checkTempState() async {
    await realTimeDatabase()
        .databaseReference
        .child('Control/Heating/On')
        .once()
        .then((DataSnapshot snapshot) {
      tempStateBool = snapshot.value;
    });
  }
```
Az értesítések log-ját ez a függvény írja be az adatbázisba:
```  
Future addEvent(String time, int currlogIndex) async {
    await databaseReference
        .child('Control/Security/Log')
        .update({'${currlogIndex}': time});
  }
```
Az automatikus fényerőállítás bekapcsolásához a függvény.
```
  Future changeMode() async {
    await getAuto();
    await databaseReference
        .child('Control/LED control')
        .update({'Auto': !autoOn!});
  }
```



**Meg kell még említeni a fő fájlban, hogy miket kell importálni, beszélni kell a pubspec-ről.**
### /lib/main.dart
A main.dart a program belépési pontja, innen kezdi el felépíteni a programot. Itt találhatók azok a függvények a fájl elején, melyek az értesítések fogadását szolgálják. A fájl nagy részét ezek teszik ki. Alap témázás történik itt még, illetve, hogy melyik az az oldal, amit megjelenítsen, esetünkben ez a moderHome.dart.
```
import 'package:firebase_database/firebase_database.dart';
import 'package:firebase_messaging/firebase_messaging.dart';
import 'package:flutter/material.dart';
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:smart_home/colors.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:smart_home/pages/homePage.dart';
import 'package:smart_home/pages/moderHome.dart';
import 'package:google_fonts/google_fonts.dart';

Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp();
  print('Handling a background message ${message.messageId}');
  print(message.data);
  flutterLocalNotificationsPlugin.show(
      message.data.hashCode,
      message.data['title'],
      message.data['body'],
      NotificationDetails(
        android: AndroidNotificationDetails(
          channel.id,
          channel.name,
          channelDescription: channel.description,
        ),
      ));
}

const AndroidNotificationChannel channel = AndroidNotificationChannel(
  'high_importance_channel', // id
  'High Importance Notifications', // title
  description:
      'This channel is used for important notifications.', // description
  importance: Importance.high,
);

final FlutterLocalNotificationsPlugin flutterLocalNotificationsPlugin =
    FlutterLocalNotificationsPlugin();

//a main a program belépő pontja
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
/////////////////
  FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);
  await flutterLocalNotificationsPlugin
      .resolvePlatformSpecificImplementation<
          AndroidFlutterLocalNotificationsPlugin>()
      ?.createNotificationChannel(channel);
////////////////
  runApp(MyApp());
}

class MyApp extends StatefulWidget {
  MyApp({Key? key}) : super(key: key);

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  //////////////
  final DatabaseReference _database = FirebaseDatabase().reference();
  FirebaseMessaging? _fcm;
  String? message;
  String? token;

////////////////////
  @override
  void initState() {
    // TODO: implement initState
    super.initState();
    var initialzationSettingsAndroid =
        AndroidInitializationSettings('@mipmap/ic_launcher');
    var initializationSettings =
        InitializationSettings(android: initialzationSettingsAndroid);
    flutterLocalNotificationsPlugin.initialize(initializationSettings);
    FirebaseMessaging.onMessage.listen((RemoteMessage message) {
      RemoteNotification? notification = message.notification;
      AndroidNotification? android = message.notification?.android;
      if (notification != null && android != null) {
        flutterLocalNotificationsPlugin.show(
            notification.hashCode,
            notification.title,
            notification.body,
            NotificationDetails(
              android: AndroidNotificationDetails(
                channel.id,
                channel.name,
                channelDescription: channel.description,
                icon: android.smallIcon,
              ),
            ));
      }
    });
    getToken();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
          fontFamily: GoogleFonts.raleway().fontFamily,
          splashColor: Colors.transparent,
          highlightColor: Colors.transparent,
          textTheme: TextTheme(
            bodyText1: TextStyle(),
            bodyText2: TextStyle(),
          ).apply(bodyColor: MyColors.primaryBlack)),
      title: 'Smart Home Control',
      home: MaterialHome(),
    );
  }

  getToken() async {
    token = await FirebaseMessaging.instance.getToken();
    setState(() {
      token = token;
    });
    final DatabaseReference _database = FirebaseDatabase().reference();
    _database.child('fcm-token/${token}').set({"token": token});
  }
}

```
### /lib/colors.dart
Ebben a fájlban vannak az előre létrehozott színek, színkkóddal, vagy épp előre beállított színekkel. Emellett pedig egy áttűnés, mely a  főoldalon látható.
```
import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart';

class MyColors {
  static Color primaryBlack = Color(0xff16121f);
  static Color background = Colors.grey.shade50;
  static Color middleGrey = Color(0xff848082);
  static Color secondGrey = Colors.grey.shade200;
}

BoxDecoration linearDec = BoxDecoration(
    gradient: LinearGradient(
        colors: [Color(0xFFd6d6d6), Color(0xFFfafafa)],
        begin: Alignment.bottomCenter,
        end: Alignment.topCenter));

```
### /lib/pages
Ebben a mappában találhatóak azoka fájlok, melyekben az alkalmazásban megjelenő oldalak vannak. Az app struktúráját tekintve három fő oldalra tagolható. A **Color Picker**, a **moderHome**, és a **Heating**. Ezek működése a felhasználói dokumentációban van részletezve, most a leíró kódjukra koncentrálok. 


#### moderHome.dart
Ebben található meg az app kezdőoldala tulajdonképpen, mely két részből áll. A két rész szintén két külön .dart fájlban található. Egyik a **control.dart** mely a vezérlés oldala, innen lehet elérni az egyes eszközök vezérlési felületét. A másik a **homePage.dart**, mely a biztonsági értesítéseket mutatja. Ez egy nagyon rövid kódból álló fájl, hiszen ez csak úgymond összefogja a másik kettőt, és mint vászon, megjeleníti őket.
Változókat itt nem kezelünk, csak felépítjük az oldalt. Egymás alatt tagolva található itt egy LayoutBuilder, mely segít a megfelelő telefonméretekhez adaptálódni, a TabController két részre osztja a felületet. Ezen részeket "tab"-okkal lehet elérni. AppBar-ra is szükség van, ennek kódja ki van szervezve az obejktumok közé, itt csak meghívjuk. Nem szabad megfeledkezni az importálandó fájlokról, és könyvtárakról sem. Nem térek ki ezek mindegyikére, csak amik feltétlenül magyarázatra szorulnak. A fájl alján pedig meghívjuk a két oldalunkat.
```
// ignore_for_file: file_names
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';
import 'package:smart_home/colors.dart';
import 'package:smart_home/objects/appBar.dart';
import 'package:smart_home/pages/control.dart';
import 'package:smart_home/pages/heating.dart';
import 'package:smart_home/pages/homePage.dart';
import 'package:tabnavigator/tabnavigator.dart';

class MaterialHome extends StatefulWidget {
  const MaterialHome({Key? key}) : super(key: key);

  @override
  _MaterialHomeState createState() => _MaterialHomeState();
}

class _MaterialHomeState extends State<MaterialHome> {
  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, BoxConstraints constraints) {
        return DefaultTabController(
          length: 2,
          child: Container(
            decoration: linearDec,
            child: Scaffold(
              // backgroundColor: Colors.transparent,
              appBar: PreferredSize(
                child: appBar(
                  tabBar: TabBar(
                    labelStyle:
                        TextStyle(fontSize: constraints.maxHeight * 0.025),
                    indicatorColor: Colors.transparent,
                    indicatorWeight: 0.1,
                    labelColor: MyColors.primaryBlack,
                    unselectedLabelColor: Colors.grey,
                    tabs: const [
                      Tab(
                        text: 'Control',
                      ),
                      Tab(
                        text: 'Security',
                      )
                    ],
                  ),
                  title: 'Hello!',
                ),
                preferredSize: Size.fromHeight(constraints.maxHeight * 0.15),
              ),
              body: Stack(children: [
                TabBarView(
                  children: [
                    Control(),
                    AlertPage(),
                  ],
                ),
              ]),
            ),
          ),
        );
      },
    );
  }
}

```

#### control.dart
Ezen kis kártyákon látható, hogy milyen értékei vannak a ház adott elemének. Pl. a lámpa színe, vagy épp a hőmérséklet. Ezekre a kártyákra rányomva jelennek meg a vezérlők, a biztonsági rendszert kivéve, melynek nincs külön vezérlése. Ez már kicsit bonyolultabb. Map-eket használunk a felhőből beérkező adatok tárolására, valamint külső kártyán megjelenő színt is tároljuk egy változóban. A dizájn időjárás képet egy Stack-kel elhelyezzük minden mögé, efőlé kerülnek egy oszlopba a kártyák. A megjelenő adatok egy StreamBuilderrel vannak kirajzolva, melynek lényege, hogy amint változik az adat az adatbázisban egyből változik itt is. A kártyák az objektumokban vannak létrehozva, itt csak példányosításra kerülnek, és megkapják a megfelelő tulajdonságaikat.
```
import 'package:firebase_database/firebase_database.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:smart_home/objects/cards.dart';
import 'package:smart_home/pages/colorPicker2.dart';
import 'package:smart_home/pages/heating.dart';
import 'package:smart_home/services/realtimeDatabaseService.dart';

class Control extends StatefulWidget {
  const Control({Key? key}) : super(key: key);

  @override
  _ControlState createState() => _ControlState();
}

class _ControlState extends State<Control> {
  Color? color;
  Map<dynamic, dynamic>? colorData;
  Map<dynamic, dynamic>? tempData;
  Map<dynamic, dynamic>? secData;

  @override
  void initState() {
    // TODO: implement initState
    super.initState();
    // checkTempState();
  }

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, BoxConstraints constraints) {
        return Stack(
          children: [
            Positioned(
                bottom: 200,
                right: -300,
                child: Image(image: AssetImage('assets/cloudsunny.png'))),
            Scaffold(
              backgroundColor: Colors.transparent,
              body: Row(
                children: [
                  Expanded(
                    flex: 3,
                    child: Padding(
                      padding: EdgeInsets.only(
                          bottom: constraints.maxHeight * 0.05,
                          top: constraints.maxHeight * 0.03),
                      child: Column(
                        mainAxisAlignment: MainAxisAlignment.spaceAround,
                        children: [
                          StreamBuilder(
                              stream: realTimeDatabase()
                                  .databaseReference
                                  .child('Control/LED control/')
                                  .onValue,
                              builder: (context, AsyncSnapshot snapshot) {
                                if (snapshot.hasData) {
                                  colorData = snapshot.data.snapshot.value;
                                  color = Color.fromARGB(
                                    (colorData!['Brightness'] * 2.55).round(),
                                    (colorData!['Colors']['Red']),
                                    (colorData!['Colors']['Green']),
                                    (colorData!['Colors']['Blue']),
                                  );
                                  return ControlCard(
                                    only: false,
                                    height: constraints.minHeight * 0.25,
                                    width: constraints.minWidth * 0.6,
                                    constraints: constraints,
                                    title: 'Lámpa',
                                    switchValue:
                                        color!.alpha == 0 ? false : true,
                                    primaryProp: 'Szín',
                                    primaryValue: Container(
                                      decoration: BoxDecoration(
                                          shape: BoxShape.circle, color: color),
                                      height: constraints.maxHeight * 0.03,
                                    ),
                                    secondaryProp: 'Brightness',
                                    secondaryValue:
                                        '${colorData!['Brightness']}%',
                                    onSwitchChange: () =>
                                        realTimeDatabase().turnLightOnOff(),
                                    wichPageToOpen: ColorPickerPage(),
                                  );
                                } else {
                                  return CircularProgressIndicator();
                                }
                              }),
                          StreamBuilder(
                              stream: realTimeDatabase()
                                  .databaseReference
                                  .child('Control/Heating/')
                                  .onValue,
                              builder: (context, AsyncSnapshot snapshot) {
                                if (snapshot.hasData) {
                                  tempData = snapshot.data.snapshot.value;
                                  return ControlCard(
                                    only: false,
                                    height: constraints.minHeight * 0.25,
                                    width: constraints.minWidth * 0.6,
                                    constraints: constraints,
                                    title: 'Termosztát',
                                    switchValue: tempData!['On'],
                                    primaryProp: 'Temp',
                                    primaryValue:
                                        Text('${tempData!['currTemp']}°'),
                                    secondaryValue: '${tempData!['Humidity']}%',
                                    secondaryProp: 'Humidity',
                                    onSwitchChange: () =>
                                        realTimeDatabase().turnTempOnOff(),
                                    wichPageToOpen: Heating(),
                                  );
                                } else {
                                  return CircularProgressIndicator();
                                }
                              }),
                          StreamBuilder(
                              stream: realTimeDatabase()
                                  .databaseReference
                                  .child('Control/Security/')
                                  .onValue,
                              builder: (context, AsyncSnapshot snapshot) {
                                if (snapshot.hasData) {
                                  secData = snapshot.data.snapshot.value;
                                  return ControlCard(
                                    only: true,
                                    height: constraints.minHeight * 0.15,
                                    width: constraints.minWidth * 0.6,
                                    constraints: constraints,
                                    title: 'Biztonsági rendszer',
                                    switchValue: secData!['On'],
                                    primaryProp: '',
                                    primaryValue: Text(''),
                                    secondaryValue: '',
                                    secondaryProp: '',
                                    onSwitchChange: () {
                                      print("Lefutok ám");
                                      realTimeDatabase().turnSecOnOff();
                                    },
                                  );
                                } else {
                                  return CircularProgressIndicator();
                                }
                              }),
                          SizedBox(
                            height: constraints.maxHeight * 0.01,
                          )
                        ],
                      ),
                    ),
                  ),
                  Expanded(child: Container()),
                ],
              ),
            ),
          ],
        );
      },
    );
  }
}

```

#### colorPicker2.dart
Tekintsünk el a névhasználattól, nem ő az első verziója az oldalnak. Ez a fájl tartalmazza a color pickert. Ezen az oldalon lehet beállítani a LED csík színét, fényerőt. Ezek mellett pedig ki, és bekapcsolni lehet, valamint manuális vezérlésről átállítani automatikus működésűre. Utóbbi esetében a LED adaptálódik a külső fényviszonyokhoz. Ebben a fájlban találhatóak még függvények, melyek az adatbázis elérését hivatottak szolgálni, és nehézkes lett volna megoldani kiszervezni őket. A színekhez kapcsolódó mindenféle változó található itt. 
```
// ignore_for_file: file_names

import 'package:firebase_database/firebase_database.dart';
import 'package:flutter/material.dart';
import 'package:flutter_colorpicker/flutter_colorpicker.dart';
import 'package:smart_home/colors.dart';
import 'package:smart_home/objects/appBar.dart';
import 'package:smart_home/objects/buttons.dart';
import 'package:smart_home/services/realtimeDatabaseService.dart';


//LED csík színének beállításának oldala
class ColorPickerPage extends StatefulWidget {
  const ColorPickerPage({Key? key}) : super(key: key);

  @override
  _ColorPickerPageState createState() => _ColorPickerPageState();
}

class _ColorPickerPageState extends State<ColorPickerPage> {
  Color _pickerColor = Colors.red;
  int currBr = 0;
  bool lightIsOn = true;
  bool _isSwitched = true;
  Map<dynamic, dynamic>? data;
  bool pickerAbsorbed = false;
  bool pageAbsorbed = false;
  bool? autoOn;
  //ez a metódus változtat a színen, amit megjelenít a color picker, valamint menti a színt, és a beállított fényerőt
  //utóbbit fel is tölti realtime az adatbázisba, ezáltal a csúszkát használva folyamatosan változtatható
  void changeColor(Color color) {
    _pickerColor = color;
    // _brightness = color.alpha;
    realTimeDatabase().updateBrightness((color.alpha / 2.55).round());
  }

  //feltölti a színt az adatbázisba
  void sendData() async {
    await realTimeDatabase()
        .updateColor(_pickerColor.red, _pickerColor.green, _pickerColor.blue);
  }

  Future getAuto() async {
    await realTimeDatabase()
        .databaseReference
        .child('Control/LED control/Auto')
        .once()
        .then((DataSnapshot snapshot) => autoOn = snapshot.value);
  }

  @override
  void initState() {
    // TODO: implement initState
    super.initState();
    getAuto();
  }

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (BuildContext context, BoxConstraints constraints) => Container(
        decoration: linearDec,
        child: Scaffold(
          // backgroundColor: Colors.transparent,
          appBar: PreferredSize(
            child: appBar(
              leading: Padding(
                padding: EdgeInsets.only(left: constraints.maxWidth * 0.03),
                child: GestureDetector(
                  child: Icon(
                    Icons.arrow_back_outlined,
                    color: MyColors.primaryBlack,
                    size: constraints.maxHeight * 0.04,
                  ),
                  onTap: () => Navigator.of(context).pop(),
                ),
              ),
              title: '',
            ),
            preferredSize: Size.fromHeight(constraints.maxHeight * 0.07),
          ),
          body:
              //itt elegendő un. future-t használni stream helyett, mivel nem kell folyamatos adatfolyamra számítani az adatbázisból
              FutureBuilder(
                  future: realTimeDatabase()
                      .databaseReference
                      .child('/Control/LED control/')
                      .once(),
                  builder: (BuildContext context,
                      AsyncSnapshot<DataSnapshot> snapshot) {
                    if (snapshot.hasData) {
                      data = snapshot.data!.value;
                      _pickerColor = Color.fromARGB(
                        (data!['Brightness'] * 2.55).round(),
                        (data!['Colors']['Red']),
                        (data!['Colors']['Green']),
                        (data!['Colors']['Blue']),
                      );
                      // _brightness = (data!['Brightness'] * 2.55).round();
                      return Column(
                        children: [
                          Align(
                            alignment: Alignment.centerLeft,
                            child: Padding(
                              padding:
                                  EdgeInsets.all(constraints.maxHeight * 0.02),
                              child: Title(
                                  color: Colors.black,
                                  child: Text(
                                    'Color Picker',
                                    style: TextStyle(
                                        fontSize: constraints.maxHeight * 0.04),
                                  )),
                            ),
                          ),
                          Padding(
                            padding: EdgeInsets.symmetric(
                                vertical: constraints.maxHeight * 0.02),
                            child: ColorPicker(
                              displayThumbColor: true,
                              pickerColor: _pickerColor,
                              onColorChanged: changeColor,
                              showLabel: false,
                              pickerAreaHeightPercent: 1,
                              colorPickerWidth: constraints.maxWidth * 0.75,
                              enableAlpha: true,
                              pickerAreaBorderRadius: BorderRadius.circular(
                                  constraints.maxHeight * 0.03),
                            ),
                          ),
                          SendButton(
                            onPressed: () => sendData(),
                            constraints: constraints,
                          ),
                          Padding(
                            padding:
                                EdgeInsets.all(constraints.maxHeight * 0.05),
                            child: Row(
                              mainAxisAlignment: MainAxisAlignment.spaceBetween,
                              children: [
                                Text(
                                  data!['Auto']
                                      ? 'Turn auto on'
                                      : 'Turn auto off',
                                  style: TextStyle(
                                      fontSize: constraints.maxHeight * 0.03),
                                ),
                                Transform.scale(
                                  scale: constraints.maxWidth * 0.0045,
                                  child: Switch(
                                    activeColor: Colors.white,
                                    activeTrackColor: MyColors.primaryBlack,
                                    inactiveTrackColor: MyColors.secondGrey,
                                    value: autoOn!,
                                    onChanged: (bool value) {
                                      setState(() {
                                        autoOn = value;
                                      });
                                      realTimeDatabase().changeMode();
                                    },
                                  ),
                                ),
                              ],
                            ),
                          ),
                        ],
                      );
                    } else {
                      return const Center(
                        child: CircularProgressIndicator(),
                      );
                    }
                  }),
        ),
      ),
    );
  }
}
```

#### homePage.dart
Ebben található az app kezdőoldala, mely megjelenik megnyitás után. Itt a biztonsági rendszer kontrollja található. Itt jelennek meg a biztonsági értesítések, melyek akkor érkeznek, ha a rendszer valamilyen mozgást érzékelt. Természetesen ez is kikapcsolható, hiszen ha otthon vagyunk nem szeretnénk, hogy folyamatosan riasszon. Ezzel a fájllal kezeljük a beérkező események megjelenítését. 
```
// ignore_for_file: file_names

import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_database/firebase_database.dart';
// import 'package:firebase_messaging/firebase_messaging.dart';
import 'package:flutter/material.dart';
import 'package:intl/date_symbol_data_local.dart';
// import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:smart_home/main.dart';
import 'package:smart_home/objects/buttons.dart';
import 'package:smart_home/objects/cards.dart';
import 'package:smart_home/pages/colorPicker2.dart';
// import 'package:smart_home/services/localNotification.dart';
import 'package:smart_home/services/realtimeDatabaseService.dart';
import 'package:intl/intl.dart';

class AlertPage extends StatefulWidget {
  const AlertPage({Key? key}) : super(key: key);

  @override
  _AlertPageState createState() => _AlertPageState();
}

class _AlertPageState extends State<AlertPage> {
  List secEvents = [];
  bool secState = true;
  int currLengthOfEvents = 0;
  bool currMotionDetect = true;
  int currLogIndex = 0;

  //ez a függvény kérdezi le az adatbázisból hogy be van-e kapcsolva, vagy nem
  //erre azért van szükség, hogy a bekapcsológomb megfelelően jelenjen meg megnyitáskor
  Future checkSecState() async {
    await realTimeDatabase()
        .databaseReference
        .child('Control/Security/On')
        .once()
        .then((DataSnapshot snapshot) {
      secState = snapshot.value;
    });
  }

  Future checkNotiState() async {
    await realTimeDatabase()
        .databaseReference
        .child('notification/status')
        .once()
        .then((DataSnapshot snapshot) {
      currMotionDetect = snapshot.value;
    });
  }

  //ez a metódus fut le minden megnyitáskor
  @override
  void initState() {
    super.initState();
    checkSecState();
    checkNotiState();
    currLogIndex = currLengthOfEvents;
    Intl.defaultLocale = 'hu_HU';
    initializeDateFormatting('hu');
  }

  @override
  Widget build(BuildContext context) {
    //stream-et használunk, hogy minden értesítés egyből a listában is megjelenjen
    // initializeDateFormatting('hu');

    return StreamBuilder(
        stream: realTimeDatabase()
            .databaseReference
            .child('notification/status')
            .onValue,
        builder: (context, AsyncSnapshot snapshot) {
          if (snapshot.hasData &&
              snapshot.data!.snapshot.value != currMotionDetect) {
            currMotionDetect = snapshot.data!.snapshot.value;
            realTimeDatabase().addEvent(
                DateFormat.yMMMMEEEEd().add_Hm().format(DateTime.now()),
                currLogIndex);
            currLogIndex++;
          }
          return LayoutBuilder(
              builder: (context, BoxConstraints constraints) => Stack(
                    children: [
                      Positioned(
                          bottom: 200,
                          left: -213,
                          child: Image(
                              image: AssetImage('assets/cloudsunny.png'))),
                      Scaffold(
                          backgroundColor: Colors.transparent,
                          body: Column(
                            children: [
                              Padding(
                                padding: EdgeInsets.all(
                                    constraints.maxHeight * 0.02),
                                child: Text(
                                  'Biztonsági értesítések',
                                  style: TextStyle(
                                      fontSize: constraints.maxHeight * 0.03),
                                ),
                              ),
                              Expanded(
                                child: StreamBuilder<Object>(
                                    stream: realTimeDatabase()
                                        .databaseReference
                                        .child('Control/Security/Log')
                                        .onValue,
                                    builder: (context, AsyncSnapshot snapshot) {
                                      if (snapshot.hasData) {
                                        secEvents.clear();
                                        DataSnapshot dataValues =
                                            snapshot.data.snapshot;
                                        List values = dataValues.value;
                                        for (var value in values) {
                                          secEvents.add(value);
                                        }
                                        List secEventsRev =
                                            secEvents.reversed.toList();

                                        currLengthOfEvents = secEvents.length;

                                        return ListView.builder(
                                            physics: BouncingScrollPhysics(),
                                            shrinkWrap: true,
                                            itemCount: secEvents.length,
                                            itemBuilder: (BuildContext context,
                                                int index) {
                                              return AlertCard(
                                                  date: secEventsRev[index]);
                                            });
                                      } else {
                                        return const Center(
                                            child: CircularProgressIndicator());
                                      }
                                    }),
                              )
                            ],
                          )),
                    ],
                  ));
        });
  }
}
```


#### heating.dart
A termosztátot ez a fájl tartalmazza. Mutatja a jelenlegi hőmérsékletet, és beállítható a kívánt érték is. Amint a hőmérséklet eléri ezt a kívánt értéket, az alkalmazás értesítést küld. A rendszer képes a páratartalmat is mérni, és ezt is megjeleníti a felület. 
```
import 'package:firebase_database/firebase_database.dart';
import 'package:flutter/material.dart';
import 'package:sleek_circular_slider/sleek_circular_slider.dart';
import 'package:smart_home/colors.dart';
import 'package:smart_home/objects/appBar.dart';
import 'package:smart_home/objects/buttons.dart';
import 'package:smart_home/objects/cards.dart';
import 'package:smart_home/services/realtimeDatabaseService.dart';
import 'dart:math' as math;

//ebben a fájlban található a termosztát vezérlő oldala
class Heating extends StatefulWidget {
  const Heating({Key? key}) : super(key: key);

  @override
  _HeatingState createState() => _HeatingState();
}

class _HeatingState extends State<Heating> {
  double temp = 0;
  bool? tempState;
  Map<dynamic, dynamic>? tempData;

  //lekérjük a legutóbb beállított kívánt hőmérsékletet
  //
  Future getTemp() async {
    await realTimeDatabase()
        .databaseReference
        .child('Control/Heating/Temp')
        .once()
        .then((DataSnapshot snapshot) {
      temp = (snapshot.value).toDouble();
    });
  }

  Future checkTempState() async {
    await realTimeDatabase()
        .databaseReference
        .child('Control/Heating/On')
        .once()
        .then((DataSnapshot snapshot) {
      tempState = snapshot.value;
    });
  }

  @override
  void initState() {
    // TODO: implement initState
    super.initState();
    getTemp();
    checkTempState();
  }

  @override
  Widget build(BuildContext context) {
    //stream-et haszálunk, hogy állandóan változó hőmérséklet megjelenjen
    return LayoutBuilder(
        builder: (context, BoxConstraints constraints) => Scaffold(
              // backgroundColor: Colors.transparent,
              appBar: PreferredSize(
                child: appBar(
                  leading: Padding(
                    padding: EdgeInsets.only(left: constraints.maxWidth * 0.03),
                    child: GestureDetector(
                      child: Icon(
                        Icons.arrow_back_outlined,
                        color: MyColors.primaryBlack,
                        size: constraints.maxHeight * 0.04,
                      ),
                      onTap: () => Navigator.of(context).pop(),
                    ),
                  ),
                  title: '',
                ),
                preferredSize: Size.fromHeight(constraints.maxHeight * 0.07),
              ),
              body: StreamBuilder(
                  stream: realTimeDatabase()
                      .databaseReference
                      .child('Control/Heating/')
                      .onValue,
                  builder: (context, AsyncSnapshot snapshot) {
                    if (snapshot.hasData) {
                      tempData = snapshot.data.snapshot.value;
                      return Center(
                        child: Column(
                          children: [
                            Align(
                              alignment: Alignment.centerLeft,
                              child: Padding(
                                padding: EdgeInsets.all(
                                    constraints.maxHeight * 0.02),
                                child: Title(
                                    color: Colors.black,
                                    child: Text(
                                      'Hőmérsékélet',
                                      style: TextStyle(
                                          fontSize:
                                              constraints.maxHeight * 0.04),
                                    )),
                              ),
                            ),
                            AbsorbPointer(
                              absorbing: !tempData!['On'],
                              child: Padding(
                                padding: EdgeInsets.symmetric(
                                    vertical: constraints.maxHeight * 0.02),
                                child: Stack(
                                    alignment: Alignment.center,
                                    children: [
                                      Center(
                                        child: Container(
                                          decoration: BoxDecoration(
                                              boxShadow: [
                                                BoxShadow(
                                                  color: Colors.grey,
                                                  offset:
                                                      Offset(0.0, 10), //(x,y)
                                                  blurRadius: 9,
                                                ),
                                                BoxShadow(
                                                  color: Colors.grey.shade100,
                                                  offset:
                                                      Offset(-10, 0), //(x,y)
                                                  blurRadius: 9,
                                                ),
                                              ],
                                              color: MyColors.background,
                                              shape: BoxShape.circle),
                                          height: constraints.maxHeight * 0.27,
                                        ),
                                      ),
                                      Center(
                                        child: SleekCircularSlider(
                                            appearance:
                                                CircularSliderAppearance(
                                                    customWidths: CustomSliderWidths(
                                                        trackWidth: constraints
                                                                .maxWidth *
                                                            0.002,
                                                        progressBarWidth:
                                                            constraints
                                                                    .maxWidth *
                                                                0.014,
                                                        handlerSize: constraints
                                                                .maxWidth *
                                                            0.03),
                                                    customColors: CustomSliderColors(
                                                        trackColor:
                                                            MyColors.middleGrey,
                                                        progressBarColor:
                                                            MyColors
                                                                .primaryBlack,
                                                        dotColor: MyColors
                                                            .primaryBlack,
                                                        hideShadow: true),
                                                    angleRange: 360,
                                                    size: constraints.maxWidth *
                                                        0.7,
                                                    infoProperties:
                                                        InfoProperties(modifier:
                                                            (double value) {
                                                      final roundedValue = value
                                                          .toStringAsFixed(1);
                                                      return '$roundedValue °C';
                                                    })),
                                            min: 0,
                                            max: 40,
                                            initialValue: temp,
                                            onChange: (double value) {
                                              realTimeDatabase().updateTemp(
                                                  double.parse(value
                                                      .toStringAsFixed(1)));
                                            }),
                                      )
                                    ]),
                              ),
                            ),
                            Row(
                              mainAxisAlignment: MainAxisAlignment.spaceAround,
                              children: [
                                TempPropCard(
                                    constraints: constraints,
                                    dataType: 'hőmérséklet',
                                    data: '${tempData!['currTemp']}°C'),
                                TempPropCard(
                                    constraints: constraints,
                                    dataType: 'páratartalom',
                                    data: '${tempData!['Humidity']}%')
                              ],
                            ),
                            Padding(
                              padding:
                                  EdgeInsets.all(constraints.maxHeight * 0.05),
                              child: Row(
                                mainAxisAlignment:
                                    MainAxisAlignment.spaceBetween,
                                children: [
                                  Text(
                                    tempState == false ? 'Turn on' : 'Turn off',
                                    style: TextStyle(
                                        fontSize: constraints.maxHeight * 0.03),
                                  ),
                                  Transform.scale(
                                    scale: constraints.maxWidth * 0.0045,
                                    child: Switch(
                                      activeColor: Colors.white,
                                      activeTrackColor: MyColors.primaryBlack,
                                      inactiveTrackColor: MyColors.secondGrey,
                                      value: tempData!['On'],
                                      onChanged: (bool value) {
                                        setState(() {
                                          tempState = value;
                                        });
                                        realTimeDatabase().turnTempOnOff();
                                      },
                                    ),
                                  ),
                                ],
                              ),
                            ),
                            // SizedBox(
                            //   height: constraints.maxHeight * 0.06,
                            // )
                          ],
                        ),
                      );
                    } else {
                      return const Center(
                        child: CircularProgressIndicator(),
                      );
                    }
                  }),
            ));
  }
}
```