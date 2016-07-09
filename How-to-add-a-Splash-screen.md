To add a **Splash Screen** in Android app, first create an **full-screen Activity**, then create a **Handler** class object as follows,

    Handler mHandler = new Handler() {
        @Override
        public void handleMessage(android.os.Message msg) {
            mHandler.removeMessages(1);
           Intent intent = new Intent(mContext, LoginActivity.class);
            startActivity(intent);
            finish();

        }
    };

After create the Handler class object then schedule message to thread's queue to execute the after some point of time in future. If so, we can schedule a time to make delay for sometime (in milliseconds) to navigate to home activity. 

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);
        mContext = SplashActivity.this;
        getSupportActionBar().hide();
        mHandler.sendEmptyMessageDelayed(1, 3000);
    }

the above code sending an empty message to Handler function code, that code will execute after 3000 milliseconds. 