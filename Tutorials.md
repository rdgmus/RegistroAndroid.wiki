#Tutorials
***

###1.  android-connecting-to-server-mysql
>####1.1. Good tutorial here
[android-connecting-to-server-mysql](http://m-zeeshanarif.blogspot.it/2013/05/android-connecting-to-server-mysql.html)

You must have:
>####1.2. XAMPP installed with server Apache and MySQL server running

>####1.3. Php file for testing under ```htdocs/``` (our name: mySqlAndroidTest.php)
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
***

###2.  android.os.NetworkOnMainThreadException
How to resolve...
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