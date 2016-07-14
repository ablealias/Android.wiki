Use below code to generate hash key/debug key of your application package,  `your.package.name` this needs to change your package name.

	try {
            PackageInfo info = getPackageManager().getPackageInfo(
                    "your.package.name",
                    PackageManager.GET_SIGNATURES);
            for (android.content.pm.Signature signature : info.signatures) {
                MessageDigest md = MessageDigest.getInstance("SHA");
                md.update(signature.toByteArray());
                Log.d("KeyHash:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
            }
        } catch (PackageManager.NameNotFoundException e) {

        } catch (NoSuchAlgorithmException e) {

	}