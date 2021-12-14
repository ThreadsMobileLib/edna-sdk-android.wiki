#### Push notifications
In order for push notification to work you need to add HMS to your project https://developer.huawei.com/consumer/en/doc/development/HMSCore-Guides/android-app-quickstart-0000001071490422

You also need to make sure that your application was added to applications table in Threads Gate database.

#### AndroidManifest changes

You need to add these meta-data element to AndroidManifest:

        <meta-data
            android:name="im.threads.threadsGateHCMProviderUid"
            android:value="YOUR_THREADS_GATE_HCM_PROVIDER_UID"/>

* im.threads.threadsGateHCMProviderUid - application id in Threads Gate database (applications table)
