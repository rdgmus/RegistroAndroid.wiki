#RegistroAndroid ![under development](https://raw.githubusercontent.com/rdgmus/Luxemburg/master/images/under%20development.png)



###Registro Elettronico per Android: Platform 4.4.2 API level 19

[Home](https://github.com/rdgmus/RegistroAndroid/wiki)

#Splash  
![splash](images/screenshot.6.png)

```ruby
State Machine
```

```ruby
MySQL Tables
```
![logintablesregistroandroid](https://cloud.githubusercontent.com/assets/9578164/5478674/8ef498fa-8636-11e4-9a1e-719f77ad653b.png)

```ruby
 Analisi del codice
```
>###java:

###[Splash.java](https://github.com/rdgmus/RegistroAndroid/blob/master/src/it/keyorchestra/registrowebapp/Splash.java)

>###layout:

###[activity_splash.xml](https://github.com/rdgmus/RegistroAndroid/blob/master/res/layout/activity_splash.xml)

***
>###Attività principale richiamata alla partenza dell'applicazione, Splash.java crea  un ```MediaPlayer```, un ```ImageButton``` e una variabile ```Boolean``` inizializzata a ```false```.
###Il motore di tutte le attività si trova nel file ```AndroidManifest.xml``` dove appunto, l'attività ```Splash.java``` è stata posta quale ```android.intent.action.MAIN``` nella categoria ```android.intent.category.LAUNCHER```, cioè la prima ad essere richiamata alla partenza dell'applicazione.

###[AndroidManifest.xml](https://github.com/rdgmus/RegistroAndroid/blob/master/AndroidManifest.xml) (estratto)

```xml
<activity
    android:name="it.keyorchestra.registrowebapp.Splash"
    android:label="@string/app_name" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />

        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

>###Vengono importate varie classi necessarie al runtime dell'applicazione...

###[Splash.java](https://github.com/rdgmus/RegistroAndroid/blob/master/src/it/keyorchestra/registrowebapp/Splash.java)
```java

package it.keyorchestra.registrowebapp;

import android.media.MediaPlayer;
import android.os.Bundle;
import android.preference.PreferenceManager;
import android.app.Activity;
import android.content.Intent;
import android.content.SharedPreferences;
import android.view.Menu;
import android.view.View;
import android.widget.ImageButton;



```

>###=> La classe ```Splash.java``` crea  un ```MediaPlayer```, un ```ImageButton``` e una variabile ```Boolean``` inizializzata a ```false```.

```java
public class Splash extends Activity {
  MediaPlayer splash_song;
  ImageButton startButton;
  Boolean started = false;
```

>###=> Viene poi richiamata ```onCreate() {}``` che linka il codice java al layout ```activity_splash.xml``` tramite identificativo di risorsa ```R.layout.activity_splash```
####{_il file ```R.java```creato automaticamente dall`ide fa da ponte tra il codice java _[controller]_ e l'aspetto visuale dell'applicativo _[view]_ tramite gli *id* contenuti in questo file_}

###_Non manomettere mai! i files nella cartella ```gen/```_ tra cui [R.java](https://github.com/rdgmus/RegistroAndroid/blob/master/gen/it/keyorchestra/registrowebapp/R.java)

```java
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_splash);
```
##1. MediaPlayer splash_song

>###Viene quindi inizializzata la risorsa ```MediaPLayer - raw/splash_sound_3.mp3``` e tramite il ```PreferenceManager``` si controlla se la preferenza è ```true``` nel qual caso fa partire la musica iniziale.

>###{_Questa preferenza puo essere, come tutte le altre, settata da un apposito menu preferenze che analizzeremo in seguito_}


###1.1. [AndroidManifest.xml](https://github.com/rdgmus/RegistroAndroid/blob/master/AndroidManifest.xml) (estratto)
L`attività presente nel manifesto.
```xml

<activity
    android:name="it.keyorchestra.registrowebapp.Prefs"
    android:label="@string/app_name" >
    <intent-filter>
        <action android:name="it.keyorchestra.registrowebapp.PREFS" />

        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>

```
###1.2. Activity: [Prefs.java](https://github.com/rdgmus/RegistroAndroid/blob/master/src/it/keyorchestra/registrowebapp/Prefs.java)
L`attività , codice java punta a ```prefs.xml```

```java
package it.keyorchestra.registrowebapp;

import android.os.Bundle;
import android.preference.PreferenceActivity;

public class Prefs extends PreferenceActivity {

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    // TODO Auto-generated method stub
    super.onCreate(savedInstanceState);
    addPreferencesFromResource(R.xml.prefs);
  }

}

```
###1.3. [res/xml/prefs.xml](https://github.com/rdgmus/RegistroAndroid/blob/master/res/xml/prefs.xml) (estratto)
Nel file xml la chiave cercata ```music``` il cui valore di default è ```TRUE```

```xml
<CheckBoxPreference
    android:defaultValue="true"
    android:key="music"
    android:summary="Splash sound on/off"
    android:title="Music" />
```
####1.3.1. [res/raw/splash_sound_3.mp3](https://github.com/rdgmus/RegistroAndroid/blob/master/res/raw/splash_sound_3.mp3)
![raw/](images/raw.png)

###1.3.2. [Splash.java](https://github.com/rdgmus/RegistroAndroid/blob/master/src/it/keyorchestra/registrowebapp/Splash.java)
```java
    splash_song = MediaPlayer.create(Splash.this, R.raw.splash_sound_3);

    SharedPreferences getPrefs = PreferenceManager
        .getDefaultSharedPreferences(getBaseContext());
    Boolean music = getPrefs.getBoolean("music", true);
    if (music)
      splash_song.start();
```
In definitiva la musica di sottofondo parte per default...ma può essere spenta consultando il menù.
***
##2. ImageButton startButton:

inizializzazione e cattura dell`evento ```OnClick() {}```

```java
    startButton = (ImageButton) findViewById(R.id.imageButtonStart);
    startButton.setOnClickListener(new View.OnClickListener() {

      @Override
      public void onClick(View v) {
        // TODO Auto-generated method stub
        splash_song.release();
        started = true;
        Intent ourStartingPoint = new Intent(
            "it.keyorchestra.registrowebapp.LIST_ACTIVITY");
        startActivity(ourStartingPoint);
      }
    });
```
##3. Thread timer

Imposta la durata della musica iniziale dopo cui rilascia l`attività per richiamare la prima vera e propria attività dell`applicazione.


```java
    Thread timer = new Thread() {

      @Override
      public void run() {
        // TODO Auto-generated method stub
        try {
          sleep(12000);
        } catch (InterruptedException e) {
          e.printStackTrace();
        } finally {
          if (!started) {
            splash_song.release();
            Intent ourStartingPoint = new Intent(
                "it.keyorchestra.registrowebapp.LIST_ACTIVITY");
            startActivity(ourStartingPoint);
          }
        }
      }

    };
    timer.start();

  }
```
##4. onPause(){}

```java
  @Override
  protected void onPause() {
    // TODO Auto-generated method stub
    super.onPause();
    finish();
  }
```

##5. onCreateOptionsMenu(){}
```java
  @Override
  public boolean onCreateOptionsMenu(Menu menu) {
    // Inflate the menu; this adds items to the action bar if it is present.
    getMenuInflater().inflate(R.menu.splash, menu);
    return true;
  }

}
```
