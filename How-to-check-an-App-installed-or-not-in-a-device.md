If you want to find an application installed on a device, we can use the below function,

	protected boolean isAppInstalled(String packageName) {
        Intent mIntent = getPackageManager().getLaunchIntentForPackage(packageName);
        if (mIntent != null) {
            return true;
        }
        else {
            return false;
        }
    }	

You have to send the package name as parameter string. For example, if you want to check YouTube application were installed on a device just call the function as below,

`if(isAppInstalled("com.google.android.youtube")){`

  `//do something if installed`

`}else{`

 ` // do something if not installed`

`}`