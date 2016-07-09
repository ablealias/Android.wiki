To add a **Splash Screen** in Android app, first create a **full-screen Activity**, then create a **Handler** class object as follows,

    Handler mHandler = new Handler() {
        @Override
        public void handleMessage(android.os.Message msg) {
            mHandler.removeMessages(1);
           Intent intent = new Intent(mContext, LoginActivity.class);
            startActivity(intent);
            finish();

        }
    };

After create the Handler class object schedule message to thread's queue to execute the handler function for some point of time in future. If so, we can schedule a time to make delay for sometime (in milliseconds) to navigate to home activity. 

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);
        mContext = SplashActivity.this;
        getSupportActionBar().hide();
        mHandler.sendEmptyMessageDelayed(1, 3000);
    }

the above code sending an empty message Handler message queue and execute the handler function code after the time mentioned as milliseconds. 

When posting or sending to a Handler, you can either allow the item to be processed as soon as the message queue is ready to do so, or specify a delay before it gets processed or absolute time for it to be processed. The latter two allow you to implement timeouts, ticks, and other timing-based behavior.