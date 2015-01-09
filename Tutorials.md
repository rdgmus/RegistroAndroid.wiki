#Tutorials
[Home](https://github.com/rdgmus/RegistroAndroid/wiki#tutorials)
***

###1.  Android-connecting-to-server-mysql using PHP
>####1.1. Good tutorial here
[android-connecting-to-server-mysql](http://m-zeeshanarif.blogspot.it/2013/05/android-connecting-to-server-mysql.html)

You must have:
>####1.2. XAMPP installed with server Apache and MySQL server running

>####1.3. Php file for testing under ```htdocs/```
(our name: mySqlAndroidTest.php)
```php
<?php
mysql_connect("localhost","root","myzconun");
mysql_select_db("scuola");
$sql=mysql_query("SELECT `id_ruolo`, `ruolo` FROM `ruoli_utenti` WHERE 1");
while($row=mysql_fetch_assoc($sql))
	$output[]=$row;
print(json_encode($output));// this will print the output in json
mysql_close();
?>
```

>####1.4. Resolve android.os.NetworkOnMainThreadException into onCreate(){} matted
Vedi punto [2.](https://github.com/rdgmus/RegistroAndroid/wiki/Tutorials#2--androidosnetworkonmainthreadexception)

>####1.5. Call mysqlAndroidTest()
Post a request to server Apache calling php file created on [1.3.](https://github.com/rdgmus/RegistroAndroid/wiki/Tutorials#13-php-file-for-testing-under-htdocs)
which make a call to MySQL database, receive response data end return to calling client as JSON encoded nameValuePairs

```java
private void mysqlAndroidTest() {
		JSONArray jArray = null;

		String result = null;

		StringBuilder sb = null;

		InputStream is = null;

		ArrayList<NameValuePair> nameValuePairs = new ArrayList<NameValuePair>();
		// http post
		try {
			HttpClient httpclient = new DefaultHttpClient();

			// Why to use 10.0.2.2 http://localhost/mySqlAndroidTest.php
			HttpPost httppost = new HttpPost(
					"http://192.168.0.215/mySqlAndroidTest.php");
			httppost.setEntity(new UrlEncodedFormEntity(nameValuePairs));
			HttpResponse response = httpclient.execute(httppost);
			HttpEntity entity = response.getEntity();
			is = entity.getContent();
		} catch (Exception e) {
			Toast.makeText(getApplicationContext(),
					"Error in http connection: " + e.toString(),
					Toast.LENGTH_SHORT).show();
			// Log.e("log_tag", "Error in http connection"+e.toString());
		}
		// convert response to string
		try {
			BufferedReader reader = new BufferedReader(new InputStreamReader(
					is, "iso-8859-1"), 8);
			sb = new StringBuilder();
			sb.append(reader.readLine() + "\n");

			String line = "0";
			while ((line = reader.readLine()) != null) {
				sb.append(line + "\n");
			}
			is.close();
			result = sb.toString();
		} catch (Exception e) {
			Toast.makeText(getApplicationContext(),
					"Error converting result: " + e.toString(),
					Toast.LENGTH_SHORT).show();
			// Log.e("log_tag", "Error converting result "+e.toString());
		}

		String ruolo;
		try {
			jArray = new JSONArray(result);
			JSONObject json_data = null;
			for (int i = 0; i < jArray.length(); i++) {
				json_data = jArray.getJSONObject(i);
				ruolo = json_data.getString("ruolo");// here "ruolo" is
														// the column
														// name in
														// database
				Toast.makeText(getBaseContext(), "Ruolo: " + ruolo,
						Toast.LENGTH_LONG).show();
			}
		} catch (JSONException e1) {
			Toast.makeText(getBaseContext(), "No Data Found", Toast.LENGTH_LONG)
					.show();
		} catch (ParseException e1) {
			e1.printStackTrace();
		}
	}


```

>####1.6. Do something with data...

```java
Toast.makeText(getBaseContext(), "Ruolo: " + ruolo,
		Toast.LENGTH_LONG).show();
```
[<=back](https://github.com/rdgmus/RegistroAndroid/wiki#tutorials)

***

###2.  android.os.NetworkOnMainThreadException
How to resolve...@SuppressLint("NewApi")
>####2.1. @SuppressLint("NewApi") tag on Class declaration
```java
@SuppressLint("NewApi")
public class TableListExpActivity extends Activity {
```
>####2.2. @SuppressLint("NewApi") tag on onCreate(){} function
```java
@SuppressLint("NewApi")
	@Override
	protected void onCreate(Bundle savedInstanceState) {
```
>####2.3. StrictMode.ThreadPolicy recall after setContentView()
```java
super.onCreate(savedInstanceState);
		setContentView(R.layout.table_list_exp);
		StrictMode.ThreadPolicy policy = new StrictMode.ThreadPolicy.Builder().permitAll().build();
		StrictMode.setThreadPolicy(policy);
```

Un altro modo, altrettanto valido e ancora migliore è lanciare un AsyncTask con l'istruzione :

```java
new LoadScuoleTask().execute();

```
la quale lancia un task asincrono slegato dal thread principale che permette di risolvere gli accessi alla rete quando si lancia un Intent nuovo, nella  fase di creazione del layout dell'Activity relativa.

###3. Sharing Simple Data
>One of the great things about Android applications is their ability to communicate and integrate with each other. Why reinvent functionality that is not core to your application when it already exists in another application?

##[Sharing Simple Data](https://developer.android.com/training/sharing/index.html)

###4. TimePickerDialog and CalendarView widget

>A dialog is usually a small window that appears in front of the current Activity. The underlying Activity loses focus and the dialog accepts all user interaction. Dialogs are normally used for notifications that should interupt the user and to perform short tasks that directly relate to the application in progress (such as a progress bar or a login prompt).

##[MySampleCode](http://www.mysamplecode.com/2011/10/android-datepickerdialog.html)

#REGULAR EXPRESSIONS

###5. REGULAR EXPRESSIONS tester - PHP JAVASCRIPT PYTHON

>Un tool online che permette di testare le espressioni regolari e provare le stringhe che  l'espressione regolare riconosce.

##[REGULAR EXPRESSIONS tester](https://www.regex101.com/)

###6. Regular Expression Test Page for Java

>Per testare le espressioni regolari e tradurle in JAVA String

##[Regular Expression Test Page for Java](http://www.regexplanet.com/advanced/java/index.html)

#eBook utilties

###7. Calibre

>Software per la conversione di file PDF in EPUB o per realizzare il tuo primo eBook

##[Calibre](http://calibre-ebook.com/)

###8. Sigil

>Sigil is a multi-platform EPUB ebook

##[Sigil](https://code.google.com/p/sigil/)


#PDF utilities
###9. How To Quickly Split A PDF And Extract Pages On Mac OS X

>Spezzare un PDF per estrarre parti del documento originale tramite anteprima di Mac OSX su YouTUBE

##[Quickly Split A PDF](https://www.youtube.com/watch?v=DLkqUpijmpE)

###10. pdftk command-line program

>This pdftk manual documents all of its options and operations. Please consult our tutorials for some friendlier explanations. Pdftk is a command-line program, so you should use your computer terminal or command prompt to try these examples.

##[pdftk Server Manual](https://www.pdflabs.com/docs/pdftk-man-page/)

###11. k2pdfopt

>Preparazione di file PDF per la Conversione in EPUB: speciale per PDF a più colonne

##[k2pdfopt](http://www.willus.com/k2pdfopt/)

###12. Sounds

>Download free ringtones, notification sounds, message tones and more » android

##[Android Sounds](http://oringz.com/freesounds/android/)



[<=back](https://github.com/rdgmus/RegistroAndroid/wiki#tutorials)
