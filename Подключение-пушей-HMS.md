#### Подключение пушей 
Добавьте HMS в проект https://developer.huawei.com/consumer/en/doc/development/HMSCore-Guides/android-app-quickstart-0000001071490422

В Threads Gate в таблицу applications должны добавить ваше приложение (если в проекте используются firebase-пуши, то в таблице будет две записи - для каждого вида пушей)

#### Настройка AndroidManifest

Добавьте в манифест следующую meta-data:

        <meta-data
            android:name="im.threads.threadsGateHCMProviderUid"
            android:value="YOUR_THREADS_GATE_HCM_PROVIDER_UID"/>

* im.threads.threadsGateHCMProviderUid - идентификатор приложения в Threads gate (из таблицы applications)