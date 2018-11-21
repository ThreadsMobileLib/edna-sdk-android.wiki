#### Методы `ChatStyle.ChatStyleBuilder`


* `static getBuilder(final Context ctx, final String clientId, final String userName, final String data)` -  создание билдера чат стиля с установкой базовых настроек чата, где `clientId` - идентификатор клиента (обязательный параметр), `userName` - имя клиента (может быть пустым), `data` - кастомные данные приложения (может быть пустым)
  * `data` - строка в виде json, в которые можно передать кастомные параметры пользователя. Параметры которые будут отображены в общей информации о клиенте `name`, `phone`, `email`. Пример:  
    ``` 
    {
      "name": "Name Surname",
      "phone": "+7-999-999-99-99",
      "email": "e@mail.com",
      "customField":"customValue"
    }
    ```
* `setAppMarker(String appMarker)` - Устанавливает маркер приложения (используется для подключения нескольких приложений к одному серверу или реализации нескольких чатов в одном приложении)
* `showChatBackButton(final boolean showBackButton)` - показывать ли кнопку “Назад” в тулбаре, по-умолчанию `false`
* `setShowConsultSearching(final boolean show)` - показывать ли прогресс при поиске оператора, по-умолчанию `false`
* `setIsClientIdEncrypted(final boolean encrypted)` - зашифрован ли clienId, по-умолчанию `false`
* `setDebugLoggingEnabled(boolean enabled)` - писать ли дебаг сообщения в лог, по-умолчанию `false`
* `setScrollChatToEndIfUserTyping(final boolean scroll)` -  true - при открытии экранной клавиатуры чат всегда прокручивается к последнему сообщению, false - при открытии клавиатуры пользователь остается на текущей позиции истории чата (она поднимается на высоту клавиатуры), по-умолчанию `false`
* `setHistoryLoadingCount(final int count)` - количество сообщений, загружаемых при запросе истории, по-умолчанию `50`
* `setCanShowSpecialistInfo(final boolean show)` - можно ли открыть экран с информацией об операторе, по-умолчанию `true`

#### Методы `ChatController`
* `static void logoutClient(final Context ctx, final String clientId)` - Перестать получать сообщения для клиента с указанным `clientId`
* `static void setFullPushListener(final FullPushListener fullPushListener)` - Установить слушателя полных сообщений
* `static void removeFullPushListener()` - убрать слушателя полных сообщений
* `static void setShortPushListener(final ShortPushListener shortPushListener)` - Установить слушателя пуш-сообщений
* `static void removeShortPushListener()` - убрать слушателя пуш-сообщений
* `static void setPendingIntentCreator(final PendingIntentCreator pendingIntentCreator)` - Установить объект отвечающий за переход по тапу на Push-уведомление. Без переопределения этого параметра будет открываться основной экран библиотеки - `ChatActivity`.
* `static void setUnreadMessagesCountListener(final UnreadMessagesCountListener unreadMessagesCountListener)` - Установить слушателя количества непрочитанных сообщений. **Важно!** В целях защиты от утечек памяти хранение слушателя в библиотеке реализовано через *WeakReference* - убедитесь, что ссылка на него сохранена в переменную в вашем приложении.
* `static void removeUnreadMessagesCountListener()` - убрать слушателя непрочитанных. Например, для вызова в `onDestroy` у `Activity` или `onDestroyView` у `Fragment`.
* `static void getUnreadMessagesCount(final Context context, final ChatController.UnreadMessagesCountListener unreadMessagesCountListener)` - запросить обновление счетчика непрочитанных - результат будет отправлен в слушателя
