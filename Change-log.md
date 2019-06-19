## 2.48.0.3
* Fixed the failure to get `plural` of the resources of languages not supported by Threads

## 2.48.0.2
* Changes in the interface ChatStyleBuilder.getBuilder - left only one method with the mandatory parameters `getBuilder(@NonNull Context ctx, @NonNull String clientId)`
Optional parameters are included to the setters: `setClientIdSignature`, `setUserName`, `setData`

## 2.48.0.1
* The authorization of history request improved - added signature of clientID see ChatStyleBuilder, parameter clientIdSignature

## 2.48.0
* Added typing spying
* Added the display of agent's department, enabled in `ChatStyleBuilder.setChatSubtitleShowConsultOrgUnit(true)` (disabled by default)
* **IMPORTANT:** Added dependancy `implementation "com.jakewharton.rxbinding3:rxbinding:3.0.0-alpha2"`
* Hiding of menu button during operator search removed
* Bug fixed: unknown symbol at the end of the message on the earlier versions of Android
* Bug fixed: search error leading to the loss of the toolbar content and transition "back" from the chat
* Bug fixed: error then the chat title is clicked
* Bug fixed: error with style customization of parameters of `chatBodyIconsTint` and `chatToolbarTextColorResId`