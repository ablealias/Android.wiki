Use below one line code to start YouTube intent directly without asking options to open the Video url. Video_Id the YouTube video key or id.

`startActivity(new Intent(Intent.ACTION_VIEW, Uri.parse("vnd.youtube://"+Video_Id)));`