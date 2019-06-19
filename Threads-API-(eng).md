#### `ChatStyle.ChatStyleBuilder` methods


* `static getBuilder(@NonNull Context ctx, @NonNull String clientId)` -  create chat style builder and configure main settings, where `clientId` – client identifier (mandatory parameter)
* `setClientIdSignature(String clientIdSignature)` - authorization signature of `clientId`, should be genrated on your server based on `clientId` using private key RSA, then encrypted in Base64. See Backend manuals for the general scheme of signature processing  
* `setUserName(String userName)` - user name (can be emnpty)
* `setData(String data)` - app custom data as a json string (can be empty)  
Data that will be displayed as a information about the client: `name`, `phone`, `email`. Example:  
    ``` 
    {
      "name": "Name Surname",
      "phone": "+7-999-999-99-99",
      "email": "e@mail.com",
      "customField":"customValue"
    }
    ```
* `setAppMarker(String appMarker)` - set the application marker (used to connect several application to one server and to deploy several chats within one application)
* `showChatBackButton(boolean showBackButton)` - show button “Back” in the toolbar, by default `false`
* `setShowConsultSearching(boolean show)` - show progress of operator search, by default `false`
* `setIsClientIdEncrypted(boolean encrypted)` - encrypt clienId, by default `false`
* `setDebugLoggingEnabled(boolean enabled)` - – log debug messages, by default `false`
* `setScrollChatToEndIfUserTyping(boolean scroll)` -  true - upon opening of the screen keypad the chat is always scrolled to the last message, false - upon opening of the screen keypad the chat remains at the same position (but lifted by the keypad height), by default `false`
* `setHistoryLoadingCount(int count)` - the number of messages loaded upon history request, by default 50
* `setCanShowSpecialistInfo(boolean show)` - whether the screen containin operator information can be opened, by defalut true

#### `ChatController` methods
* `static void logoutClient(Context ctx, String clientId)` - stop receiving the massages from a client of the given `clientId`
* `static void setFullPushListener(FullPushListener fullPushListener)` - set the listener of full messages
* `static void removeFullPushListener()` - remove the listener of full messages
* `static void setShortPushListener(ShortPushListener shortPushListener)` - set the listener of push notification
* `static void removeShortPushListener()` - remove the listener of push notification
* `static void setPendingIntentCreator(PendingIntentCreator pendingIntentCreator)` - set the object responsible for the transition upon the push-notification tap. The main library screen `ChatActivity` will be opened if the parameter is not redefined
* `static void setUnreadMessagesCountListener(UnreadMessagesCountListener unreadMessagesCountListener)` - Уset the listener of the number of unread messages. **IMPORTANT!** In order to protect against memory leakages the storing of the listener in the library is done via WeakReference – make sure the reference is saved in the variable in your application
* `static void removeUnreadMessagesCountListener()` - remove the listener of unread messages. For example, to call inside `onDestroy` in `Activity` or `onDestroyView` in `Fragment`
* `static void getUnreadMessagesCount(Context context, ChatController.UnreadMessagesCountListener unreadMessagesCountListener)` - request the update of the counter of unread messages; the result will be sent to the listener

#### Additional
* Enabling debug-logging of the push library in AndroidManifest.xml:
  ```
  <meta-data   
	android:name="com.pushserver.android.logs"   
	android:value="true" />    
  ```