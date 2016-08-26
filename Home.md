<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.shrey02trn.my">

    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.SEND_SMS" />
    <uses-permission android:name="android.permission.READ_SMS"/>
    <uses-permission android:name="android.permission.RECEIVE_SMS"/>



    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">


        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".Main2Activity" />
        <receiver android:name=".IncomingSms"
            android:enabled="true"
            android:exported="true">
            <intent-filter>
                <action android:name="android.provider.Telephony.SMS_RECEIVED"/>
            </intent-filter>
        </receiver>
        <receiver
            android:name=".MyReceiver"
            android:enabled="true"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.PHONE_STATE"/>
            </intent-filter>
        </receiver>
    </application>

</manifest>

--------------------------------------------------------------------------------------------------------------------------
IncomingSms.java

package com.example.shrey02trn.my;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.os.Bundle;
import android.telephony.SmsManager;
import android.telephony.SmsMessage;
import android.util.Log;
import android.widget.Toast;

/**
 * Created by shrey02.TRN on 8/25/2016.
 */
public class IncomingSms extends BroadcastReceiver {




    public void onReceive(Context context, Intent intent) {
        final SmsManager sms = SmsManager.getDefault();
        // Retrieves a map of extended data from the intent.
        final Bundle bundle = intent.getExtras();
        Toast toast1 = Toast.makeText(context,
                "senderNum: ", Toast.LENGTH_LONG);
        toast1.show();
        try {

            if (bundle != null) {

                final Object[] pdusObj = (Object[]) bundle.get("pdus");

                for (int i = 0; i < pdusObj.length; i++) {

                    SmsMessage currentMessage = SmsMessage.createFromPdu((byte[]) pdusObj[i]);
                    String phoneNumber = currentMessage.getDisplayOriginatingAddress();

                    String senderNum = phoneNumber;
                    String message = currentMessage.getDisplayMessageBody();

                    Log.i("SmsReceiver", "senderNum: "+ senderNum + "; message: " + message);


                    // Show Alert
                    int duration = Toast.LENGTH_LONG;
                    Toast toast = Toast.makeText(context,
                            "senderNum: "+ senderNum + ", message: " + message, duration);
                    toast.show();

                } // end for loop
            } // bundle is null

        } catch (Exception e) {
            Log.e("SmsReceiver", "Exception smsReceiver" +e);

        }
    }





}
--------------------------------------------------------------------------------------------------------------------------
MyReceiver.java

package com.example.shrey02trn.my;

import android.app.PendingIntent;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.SharedPreferences;
import android.media.AudioManager;
import android.preference.PreferenceManager;
import android.provider.Telephony;
import android.telephony.SmsManager;
import android.telephony.TelephonyManager;
import android.util.Log;
import android.widget.CheckBox;
import android.widget.ListView;
import android.widget.Toast;
import android.widget.ToggleButton;

public class MyReceiver extends BroadcastReceiver {
   private static int lastState = TelephonyManager.CALL_STATE_IDLE;
   private static boolean iscoming;
  // private static string
    public MyReceiver() {
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        // TODO: This method is called when the BroadcastReceiver is receiving
        // an Intent broadcast.
      //  throw new UnsupportedOperationException("Not yet implemented");
        //Toast.makeText(context, "heyheh", Toast.LENGTH_SHORT).show();}
        String statestr =intent.getExtras().getString(TelephonyManager.EXTRA_STATE);
        String no =intent.getExtras().getString(TelephonyManager.EXTRA_INCOMING_NUMBER);

        //Log.i("aaaa","hey");
        if(statestr.equals(TelephonyManager.EXTRA_STATE_RINGING)) {    //Toast.makeText(context, "heyheh", Toast.LENGTH_SHORT).show();      /*  AudioManager am;
            // TelephonyManager.
            AudioManager am;
            am = (AudioManager) context.getSystemService(Context.AUDIO_SERVICE);
            am.setRingerMode(AudioManager.RINGER_MODE_SILENT);
            Toast.makeText(context,"silent on", Toast.LENGTH_SHORT).show();
            SharedPreferences sp_read = PreferenceManager.getDefaultSharedPreferences(context);
            boolean ss=sp_read.getBoolean("checked",false);
          //  Toast.makeText(context,ss+"", Toast.LENGTH_SHORT).show();
            if(ss==true)
            {
                //Intent intentt = new Intent(context,Main2Activity.class);
                PendingIntent pi=PendingIntent.getActivity(context, 0, intent,0);

                //Get the SmsManager instance and call the sendTextMessage method to send message
                SmsManager sms= SmsManager.getDefault();
                sms.sendTextMessage(no, null, "Driving.Will respond later !!", pi,null);
                Toast.makeText(context, "message sent successfully ", Toast.LENGTH_SHORT).show();

            }
        }
        else
        {

            AudioManager am;
            am = (AudioManager) context.getSystemService(Context.AUDIO_SERVICE);
            am.setRingerMode(AudioManager.RINGER_MODE_NORMAL);
            Toast.makeText(context, "silent off", Toast.LENGTH_SHORT).show();
        }

       /* String statestr =intent.getExtras().getString(TelephonyManager.EXTRA_STATE);
        String no= intent.getExtras().getString(TelephonyManager.EXTRA_INCOMING_NUMBER);
        int state=0;

            state=TelephonyManager.CALL_STATE_RINGING;

       oncalc(context,state,no);*/
    }
   protected void onIncomingcallstarted(Context ctx,String number){}
    public void oncalc(Context ctx,int state,String no){

        //if(lastState==state)
          //  return ;
        switch(state){
            case TelephonyManager.CALL_STATE_RINGING:
                iscoming =true;
                onIncomingcallstarted(ctx,no);


        }
        //if(state==TelephonyManager.CALL_STATE_RINGING)
        {


//For Normal mode
            //am.setRingerMode(AudioManager.RINGER_MODE_NORMAL);

//For Silent mode


                        //System.out.print("Received");;
                }
        // lastState=state;
    }
}
--------------------------------------------------------------------------------------------------------------------------
MainActivity.java
package com.example.shrey02trn.my;

import android.content.Context;
import android.content.Intent;
import android.media.AudioManager;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Toast;
import android.widget.ToggleButton;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

       final ToggleButton bb= (ToggleButton) findViewById(R.id.toggleButton);
       // assert bb != null;
        bb.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                //Intent intent = null;
                if (bb.getText().toString().equals("ON")) {

                    Intent intent = new Intent(MainActivity.this,Main2Activity.class);

                  //  am= (AudioManager) context.getSystemService(Context.AUDIO_SERVICE);
                    //am.setRingerMode(AudioManager.RINGER_MODE_SILENT);
                    Toast.makeText(MainActivity.this, "Safe mode on", Toast.LENGTH_SHORT).show();
                    startActivity(intent);

                }
            }
        } );

    }
}
-------------------------------------------------------------------------------------------------------------------------
Main2Activity.java
package com.example.shrey02trn.my;

import android.content.Context;
import android.preference.PreferenceManager;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.CheckBox;
import android.widget.CompoundButton;
import android.widget.Toast;
import android.content.SharedPreferences;
import android.content.SharedPreferences.Editor;
public class Main2Activity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);


        final SharedPreferences sp = PreferenceManager.getDefaultSharedPreferences(this);

        SharedPreferences.Editor editor = sp.edit();
        editor.putBoolean("checked",false);
        editor.commit();


      //  SharedPreferences sp_read = PreferenceManager.getDefaultSharedPreferences(this);
        //boolean ss=sp_read.getBoolean("checked",false);
        //Toast.makeText(Main2Activity.this,ss+"", Toast.LENGTH_SHORT).show();
        CheckBox cb =(CheckBox) findViewById(R.id.checkBox);
        cb.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {

               // Toast.makeText(getApplicationContext().this, isChecked, Toast.LENGTH_SHORT)..show();
                SharedPreferences.Editor editor = sp.edit();
                editor.putBoolean("checked",isChecked);
                editor.commit();

                SharedPreferences sp_read = PreferenceManager.getDefaultSharedPreferences(getApplicationContext());
                boolean ss=sp_read.getBoolean("checked",false);
                //Toast.makeText(Main2Activity.this,ss+"", Toast.LENGTH_SHORT).show();
            }

        });

    }
}

--------------------------------------------------------------------------------------------------------------------------
tts.java

public class MainActivity extends Activity {
    TextToSpeech t1;
    EditText ed1;
    Button b1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ed1=(EditText)findViewById(R.id.editText);
        b1=(Button)findViewById(R.id.button);

        t1=new TextToSpeech(getApplicationContext(), new TextToSpeech.OnInitListener() {
            @Override
            public void onInit(int status) {
                if(status != TextToSpeech.ERROR) {
                    t1.setLanguage(Locale.ENGLISH);
                }
            }
        });

        b1.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String toSpeak = ed1.getText().toString();
                Toast.makeText(getApplicationContext(), toSpeak,Toast.LENGTH_SHORT).show();
                t1.speak(toSpeak, TextToSpeech.QUEUE_FLUSH, null);
            }
        });
    }

    public void onPause(){
        if(t1 !=null){
            t1.stop();
            t1.shutdown();
        }
        super.onPause();
    }