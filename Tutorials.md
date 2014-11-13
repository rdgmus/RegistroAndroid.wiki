#Tutorials
***
###1.  android-connecting-to-server-mysql
>####1.1 Good tutorial here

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