#Tutorials
***

###1.  android-connecting-to-server-mysql
>####1.1. Good tutorial here
[android-connecting-to-server-mysql](http://m-zeeshanarif.blogspot.it/2013/05/android-connecting-to-server-mysql.html)

You must have:
>####1.2. XAMPP installed with server Apache and MySQL server running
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