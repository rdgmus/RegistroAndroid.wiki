#RegistroAndroid ![under development](https://raw.githubusercontent.com/rdgmus/Luxemburg/master/images/under%20development.png)



###Registro Elettronico per Android: Platform 4.4.2 API level 19

[Home](https://github.com/rdgmus/RegistroAndroid/wiki)

#Login  
![Login](images/screenshot.4.png)

[fig.1]

```ruby
MySQL Tables - LOGIN MODULE
```
![logintablesregistroandroid](https://cloud.githubusercontent.com/assets/9578164/5478674/8ef498fa-8636-11e4-9a1e-719f77ad653b.png)


##Imports:
```java
import it.keyorchestra.registrowebapp.dbMatthed.DatabaseOps;
import it.keyorchestra.registrowebapp.interfaces.ActivitiesCommonFunctions;
import it.keyorchestra.registrowebapp.scuola.util.FieldsValidator;

```
Importa le nostre classi:

<hr>
####```[registrowebapp.dbMatthed package]/DatabaseOps```

>Funzioni di interfaccia con MySQL

<hr>
####```[interfaces package]/ActivitiesCommonFunctions```

>Interfaccia ereditata dalle Activity contenente funzioni comuni

<hr>
####```[scuola.util package]/FieldsValidator```
>Funzioni per la validazione dei campi nel modulo

##class Login:
```java
public class Login extends Activity implements ActivitiesCommonFunctions{}
```

##Variabili di classe:

```java
ImageButton loginButton, bCambiaRuolo, ibFillFields, ibGotoRegister,
ibHome, pulisciButton;
TextView etRuoloScelto;
Thread myThread = null;
ImageView imShowMenu;
EditText etLoginEmail, etLoginPasswd;
private SharedPreferences getPrefs;
```

##onCreate(){}:

###Layout
(vedi [fig.1](https://github.com/rdgmus/RegistroAndroid/wiki/Login#login))
```java
setContentView(R.layout.activity_login);
```

###pulisciButton ImageButton
![pulisciButton](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/cestino128.png)

```java
pulisciButton = (ImageButton) findViewById(R.id.pulisci_campi);
registerToolTipFor(pulisciButton);
pulisciButton.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    Toast.makeText(getApplicationContext(),
    "Pulizia campi in corso...", Toast.LENGTH_SHORT).show();

    etLoginEmail.setText("");
    etLoginPasswd.setText("");
    etLoginEmail.setError(null);
    etLoginPasswd.setError(null);
  }

});
```

###ibHome ImageButton
![ibHome](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/goto_login.png)

```java
ibHome = (ImageButton) findViewById(R.id.ibHome);
ibHome.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    // Va alla pagina di login
    Toast.makeText(getApplicationContext(),
    "Re-indirizzamento a pagina iniziale in corso...",
    Toast.LENGTH_SHORT).show();

    Intent ourStartingPoint = new Intent(
    "it.keyorchestra.registrowebapp.LIST_ACTIVITY");
    startActivity(ourStartingPoint);
    finish();
  }

});
registerToolTipFor(ibHome);
```

###ibGotoRegister ImageButton
![ibGotoRegister](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/user_add96.png)

```java
ibGotoRegister = (ImageButton) findViewById(R.id.ibGotoRegister);
ibGotoRegister.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    // Va alla pagina di login
    Toast.makeText(getApplicationContext(),
    "Re-indirizzamento a Iscrizione in corso...",
    Toast.LENGTH_SHORT).show();

    Intent loginUserActivity = new Intent(
    "android.intent.action.REGISTER_USER");
    startActivity(loginUserActivity);
    finish();
  }

});
registerToolTipFor(ibGotoRegister);
```

### imShowMenu ImageButton
![ibGotoRegister](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/menu64.png)

```java
imShowMenu = (ImageButton) findViewById(R.id.imShowMenu);
imShowMenu.setOnClickListener(new OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    // Toast.makeText(getApplicationContext(),
    // "imShowMenu.OnClickListener()", Toast.LENGTH_SHORT)
    // .show();
    Toast.makeText(getApplicationContext(),
    "Richiesta menù in corso...", Toast.LENGTH_SHORT).show();

    openOptionsMenu();
  }
});
```

###loginButton ImageButton
![loginButton](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/pause.png)
![loginButton](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/exec.png)

```java
loginButton = (ImageButton) findViewById(R.id.login_button);
setLoginState(false);
registerToolTipFor(loginButton);
loginButton.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    Toast.makeText(getApplicationContext(),
    "Autenticazione credenziali in corso...",
    Toast.LENGTH_SHORT).show();
    if (!FieldsValidator.Is_Valid_Email(etLoginEmail)) {
      etLoginEmail.requestFocus();
      return;
    }

    if (!FieldsValidator.Is_Valid_Password(etLoginPasswd)) {
      etLoginPasswd.requestFocus();
      return;
    }

    DatabaseOps databaseOps = new DatabaseOps();
    // Controlla se le credenziali esistono
    String phpencoder = getPrefs.getString("phpencoder", null);
    if (phpencoder == null) {
      Toast.makeText(
      getApplicationContext(),
      "Login fallito! File dell'encoder php non valorizzato in menù preferenze?",
      Toast.LENGTH_SHORT).show();
      return;
    }

    // Controlla le credenziali dell'utente
    boolean isAuthenticated = databaseOps.AuthenticateUser(
    getApplicationContext(), etLoginEmail.getText()
    .toString(),
    etLoginPasswd.getText().toString(),
    getDatabaseIpFromPreferences(), phpencoder);

    if (isAuthenticated) {// Credenziali esistenti
      // Controlla se l'utente è locked

      SharedPreferences sharedpreferences = PreferenceManager
      .getDefaultSharedPreferences(getApplicationContext());
      Long is_locked = sharedpreferences.getLong("is_locked", -1);
      if (is_locked == 1) {
        Toast.makeText(
        getApplicationContext(),
        "L'utente ha già effettuato il login da un altro IP!\n"
        + "Oppure non ha alcun ruolo accreditato.\n"
        + "Permesso di accesso NEGATO!",
        Toast.LENGTH_SHORT).show();

        } else {

          // Controlla i permessi del ruolo di accesso prescelto
          // per l'utente salvato nelle preferenze
          String ruoloScelto = etRuoloScelto.getText().toString();
          Toast.makeText(
            getApplicationContext(),
            "Ora controllo se hai i permessi\n"
            + "per il ruolo di " + ruoloScelto,
            Toast.LENGTH_SHORT).show();

            if (databaseOps.LoggingUserHasRole(ruoloScelto,
              getApplicationContext(),
              getDatabaseIpFromPreferences())) {

                Toast.makeText(
                  getApplicationContext(),
                  "Permessi accordati!\n"
                  + "Autenticazione riuscita per il ruolo di "
                  + ruoloScelto, Toast.LENGTH_SHORT)
                  .show();
                  // Loccare l'id dell'utente: is_locked = 1
                  databaseOps.LockUserLogging(
                    getApplicationContext(),
                    getDatabaseIpFromPreferences());

                    // Lancia un nuovo Intent per andare allo userMenu
                    // del ruolo prescelto. All'interno dello user menù
                    // verranno mostrate opzioni in base al ruolo e se
                    // l'utente è un admin avrà anche la possibilità di
                    // accedere
                    // al database con tutti i permessi
                    Toast.makeText(getApplicationContext(),
                    "Ora accediamo al suo menù!",
                    Toast.LENGTH_SHORT).show();
                    } else {
                      Toast.makeText(
                        getApplicationContext(),
                        "Non hai i permessi di accesso per il ruolo di "
                        + ruoloScelto
                        + "\nPermesso di accesso NEGATO!",
                        Toast.LENGTH_SHORT).show();
                      }
                    }
                    } else {
                      Toast.makeText(getApplicationContext(),
                      "Credenziali invalide!", Toast.LENGTH_SHORT).show();
                    }
                  }
                  });


```

###bCambiaRuolo ImageButton
![bCambiaRuolo](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/admin.png)
![bCambiaRuolo](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/professor.png)
![bCambiaRuolo](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/secretary.png)
![bCambiaRuolo](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/ata.png)

```java
bCambiaRuolo = (ImageButton) findViewById(R.id.bCambiaRuolo);

registerToolTipFor(bCambiaRuolo);

bCambiaRuolo.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    Toast.makeText(getApplicationContext(),
    "Cambio Ruolo in corso...", Toast.LENGTH_SHORT).show();

    Intent i = new Intent(
    "it.keyorchestra.registrowebapp.RUOLO_UTENTE");
    startActivity(i);

  }
});
setIconRuoloScelto(bCambiaRuolo, ruoloScelto);
```

###ibFillFields ImageButton
![ibFillFields](https://raw.githubusercontent.com/rdgmus/RegistroAndroid/master/res/drawable-hdpi/fill.png)

```java
ibFillFields = (ImageButton) findViewById(R.id.ibFillFields);
registerToolTipFor(ibFillFields);
ibFillFields.setOnClickListener(new View.OnClickListener() {

  @Override
  public void onClick(View v) {
    // TODO Auto-generated method stub
    Toast.makeText(getApplicationContext(),
    "Inserimento credenziali amministratore in corso...",
    Toast.LENGTH_SHORT).show();

    String adminEmail = getPrefs.getString("adminEmail", "");
    String adminPasswd = getPrefs.getString("adminPasswd", "");
    // String adminNome = getPrefs.getString("adminNome", "");
    // String adminCognome = getPrefs.getString("adminCognome", "");
    etLoginEmail.setText(adminEmail);
    etLoginPasswd.setText(adminPasswd);
  }
});
```
