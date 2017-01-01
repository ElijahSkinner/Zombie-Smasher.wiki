Welcome to the Zombie-Smasher wiki!

**ACTIVITY_WHACKA_ZOMBIE.XML**

<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" android:layout_width="match_parent"
    android:layout_height="match_parent" android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin" tools:context=".WhackaZombie"
    android:id="@+id/">

    <TextView android:text="@string/Whack_a_Zombie" android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/textView"
        android:layout_alignParentTop="true"
        android:background="@android:color/black"
        android:textColor="@android:color/holo_green_dark"/>

    <ImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/imageView"
        android:src="@drawable/zombie"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true"
        android:background="@android:color/black"
        android:layout_below="@+id/textView" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/button_Start_Whacking"
        android:id="@+id/btnMain_Button"
        android:onClick="sendMessage"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:background="@android:color/black"
        android:textColor="@android:color/holo_green_dark"/>

</RelativeLayout>

**WHACKAZOMBIE.JAVA**

package com.skinner66gmail.elijah.whackazombie;

import android.content.Intent;
import android.support.v7.app.ActionBarActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.widget.Button;


public class WhackaZombie extends ActionBarActivity {
    static String TAG = "MainActivity";
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_whacka_zombie);
        Log.i(TAG, "Application is running, yay!");

        Button btnMain_Button = (Button) (findViewById(R.id.btnMain_Button));
        btnMain_Button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.i(TAG, "Button was clicked!");
            }
        });
    }

    public void sendMessage(View view) {
        Intent startNewActivity = new Intent(this, StartGame.class);
        startActivity(startNewActivity);
    }

**ANDROIDMANIFEST.XML**

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.skinner66gmail.elijah.whackazombie" >

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        <activity
            android:name=".WhackaZombie"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>

<activity
android:name=".ToActivity"
android:label="@string/app_name">
</activity>



