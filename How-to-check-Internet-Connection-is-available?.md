First, the following **permissions** needs to set in **AndroidManifest.xml** file,

`<uses-permission android:name="android.permission.INTERNET" />`

`<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />`

`<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>`

The following function will return **TRUE** if internet is available else return **FALSE**

	public boolean isNetworkConnectionAvailable() { 
	    ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE); 
	    NetworkInfo netInfo = cm.getActiveNetworkInfo(); 

	    if (netInfo != null && netInfo.isConnectedOrConnecting()){ 
	        return true;
	    }
	    else{
	        return false;
	    } 
	}	