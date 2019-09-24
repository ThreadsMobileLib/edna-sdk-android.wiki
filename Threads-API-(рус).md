#### Методы `ChatStyle.ChatStyleBuilder`


* `static getBuilder(@NonNull Context ctx, @NonNull String clientId)` -  создание билдера чат стиля с установкой базовых настроек чата, где `clientId` - идентификатор клиента (обязательный параметр)
* `setClientIdSignature(String clientIdSignature)` - авторизационная подпись clientId, должна генерироваться на вашем сервере на основе clientId с помощью приватного ключа RSA, затем зашифрована в Base64. По общей схеме работы с подписью см. документацию по бэкенду  
* `setUserName(String userName)` - имя клиента (может быть пустым)
* `setData(String data)` - кастомные данные приложения, в виде json строки (может быть пустым)  
Параметры которые будут отображены в общей информации о клиенте: `name`, `phone`, `email`. Пример:  
    ``` 
    {
      "name": "Name Surname",
      "phone": "+7-999-999-99-99",
      "email": "e@mail.com",
      "customField":"customValue"
    }
    ```
* `setAppMarker(String appMarker)` - Устанавливает маркер приложения (используется для подключения нескольких приложений к одному серверу или реализации нескольких чатов в одном приложении)
* `showChatBackButton(boolean showBackButton)` - показывать ли кнопку “Назад” в тулбаре, по-умолчанию `false`
* `setShowConsultSearching(boolean show)` - показывать ли прогресс при поиске оператора, по-умолчанию `false`
* `setIsClientIdEncrypted(boolean encrypted)` - зашифрован ли clienId, по-умолчанию `false`
* `setDebugLoggingEnabled(boolean enabled)` - писать ли дебаг сообщения в лог, по-умолчанию `false`
* `setScrollChatToEndIfUserTyping(boolean scroll)` -  true - при открытии экранной клавиатуры чат всегда прокручивается к последнему сообщению, false - при открытии клавиатуры пользователь остается на текущей позиции истории чата (она поднимается на высоту клавиатуры), по-умолчанию `false`
* `setHistoryLoadingCount(int count)` - количество сообщений, загружаемых при запросе истории, по-умолчанию `50`
* `setCanShowSpecialistInfo(boolean show)` - можно ли открыть экран с информацией об операторе, по-умолчанию `true`

* Методы настройки внешнего вида различных элементов чата, переопределяют настройки заданные через ресурсы. Актуальные параметры и дефолтные значения смотри в коде
  * `setChatTitleStyle` - заголовок чата
  * `setChatBodyStyle` - тело чата, сообщения
  * `setChatInputStyle` - поле ввода
  * `setPushNotificationStyle` - нотификации
  * `setImagesGalleryStyle` - галерея
  * `setRequestResolveThreadStyle` - опрос досрочного завершения
  * `setSurveyStyle` - опросы
  * `setScheduleMessageStyle` - расписание
  * `setWelcomeScreenStyle` - экран приветствия


#### Методы `ChatController`
* `static void logoutClient(Context ctx, String clientId)` - Перестать получать сообщения для клиента с указанным `clientId`
* `static void setFullPushListener(FullPushListener fullPushListener)` - Установить слушателя полных сообщений
* `static void removeFullPushListener()` - убрать слушателя полных сообщений
* `static void setShortPushListener(ShortPushListener shortPushListener)` - Установить слушателя пуш-сообщений
* `static void removeShortPushListener()` - убрать слушателя пуш-сообщений
* `static void setPendingIntentCreator(PendingIntentCreator pendingIntentCreator)` - Установить объект отвечающий за переход по тапу на Push-уведомление. Без переопределения этого параметра будет открываться основной экран библиотеки - `ChatActivity`.
* `static void setUnreadMessagesCountListener(UnreadMessagesCountListener unreadMessagesCountListener)` - Установить слушателя количества непрочитанных сообщений. **Важно!** В целях защиты от утечек памяти хранение слушателя в библиотеке реализовано через *WeakReference* - убедитесь, что ссылка на него сохранена в переменную в вашем приложении.
* `static void removeUnreadMessagesCountListener()` - убрать слушателя непрочитанных. Например, для вызова в `onDestroy` у `Activity` или `onDestroyView` у `Fragment`.
* `static void getUnreadMessagesCount(Context context, ChatController.UnreadMessagesCountListener unreadMessagesCountListener)` - запросить обновление счетчика непрочитанных - результат будет отправлен в слушателя

* `- public static boolean sendMessage(Context context, @Nullable String message, @Nullable File file)` — отправка сообщения от имени клиента (необходимо, чтобы хотя бы один из двух параметров (message или file) был не равен null). Настройки сервера позволяют отправлять файлы размером до 30 мб.

#### Дополнительно
* Включение дебаг-логирования пуш-библиотеки в AndroidManifest.xml:
  ```
  <meta-data   
	android:name="com.pushserver.android.logs"   
	android:value="true" />    
  ```