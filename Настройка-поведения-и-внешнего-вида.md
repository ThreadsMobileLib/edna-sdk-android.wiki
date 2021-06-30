#### Автоскролл
Если история чата прокручена к более старым сообщениям, в чате появляется кнопка возврата к последним сообщениям и действует следующее поведение:
- в чате получен TYPING (индикация набора входящего сообщения) = > пользователь остается на текущей позиции истории, ничего не перемещается;
- в чате получено любое входящее сообщение = > пользователь остается в текущей позиции истории, ничего не перемещается, на кнопке прокрутки появляется индикатор непрочитанных сообщений с указанием количества таких сообщений;
- пользователь отправил сообщение = > чат прокручивается к последнему сообщению пользователя.

#### Настройка поведения чата
Поведением чата управляют методы `ChatStyle`:
* `showChatBackButton(boolean showBackButton)` - показывать ли кнопку “Назад” в тулбаре, по-умолчанию `false`
* `setShowConsultSearching(boolean show)` - показывать ли прогресс при поиске оператора, по-умолчанию `false`
* `setCanShowSpecialistInfo(boolean show)` - можно ли открыть экран с информацией об операторе, по-умолчанию `true`
* `setUseExternalCameraApp(boolean useExternal)` - использовать ли внешнее приложение-камеру установленное на устройстве (по-умолчанию false)
* `setScrollChatToEndIfUserTyping(boolean scroll)` -  true - при открытии экранной клавиатуры чат всегда прокручивается к последнему сообщению, false - при открытии клавиатуры пользователь остается на текущей позиции истории чата (она поднимается на высоту клавиатуры), по-умолчанию `false`
* `setChatSubtitleShowConsultOrgUnit(boolean enabled)` - показывать подразделение агента в подзаголовке тулбара, по-умолчанию выключено

* `setSelfieEnabled(boolean enabled)` - включить функционал отправки селфи, по-умолчанию выключено
* `setIncomingMarkdownConfiguration(MarkdownConfiguration incoming)` - настройка стиля для входящих маркдаун сообщений
* `setInputEnabledDuringQuickReplies(boolean inputEnabledDuringQuickReplies)` - активно ли поле ввода, когда активен диалог с быстрыми ответами (по-умолчанию false)

## Настройка шрифтов
Задаются методами `ChatStyle`. Параметр path - путь к нужному шрифту в папке `assets` - например, `“fonts/font_name.ttf”`.
* `setDefaultFontBold(String path)` - шрифт Bold для чата в целом
* `setDefaultFontLight(String path)` - шрифт Light для чата в целом
* `setDefaultFontRegular(String path)` - шрифт Regular для чата в целом
* `setToolbarTitleFont(String path)` - шрифт текста в тулбаре для имени оператора или текста “поиск оператора”
* `setToolbarSubtitleFont(String path)` - шрифт текста в тулбаре для надписи “оператор” под именем оператора
* `setPlaceholderTitleFont(String path)` - шрифт заголовка текста на экране-заглушке (пустой экран)
* `setPlaceholderSubtitleFont(String path)` - шрифт подзаголовка на экране-заглушке (пустой экран)
* `setInputQuotedMessageAuthorFont(String path)` - шрифт имени автора цитируемого сообщения в поле ввода
* `setInputQuotedMessageFont(String path)` - шрифт текста цитируемого сообщения в поле ввода
* `setBubbleMessageFont(String path)` - шрифт текста сообщения
* `setBubbleTimeFont(String path)` - шрифт времени отправки сообщения
* `setQuoteAuthorFont(String path)` - шрифт имени автора цитируемого сообщения
* `setQuoteMessageFont(String path)` - шрифт текста цитируемого сообщения
* `setQuoteTimeFont(String path)` - Шрифт даты цитируемого сообщения
* `setMessageHeaderFont(String path)` - Шрифт даты отправки сообщений (Отображается не в самом сообщении, а в списке, как разделитель по дням)
* `setSpecialistConnectTitleFont(String path)` - Шрифт имени оператора в сообщении о его присоединении
* `setSpecialistConnectSubtitleFont(String path)` - Шрифт сопроводительного текста в сообщении о коннекте оператора
* `setTypingFont(String path)` - шрифт текста “оператор печатает”
* `setScheduleAlertFont(String path)` - шрифт текста в сообщении о недоступности чата
* `setInputTextFont(String path)` - шрифт текста в поле ввода сообщения
* `setSystemMessageFont(String path)` - шрифт системных уведомлений


## Настройка ресурсов   
См. также [[Графическая схема настроек внешнего вида]]

Список ресурсов:

### Основной экран чата

#### Приветствие (отображается, пока в чате нет сообщений)
* `R.drawable.threads_welcome_logo` - приветственое лого
* `R.string.threads_welcome_screen_title_text` - заголовок приветствия
* `R.string.threads_welcome_screen_subtitle_text` - текст подзагаловка приветствия
* `R.color.threads_welcome_screen_title` - цвет заголовка приветствия
* `R.color.threads_welcome_screen_subtitle` - цвет подзагаловка приветствия
* `R.dimen.threads_welcome_screen_title` - размер шрифта в заголовке приветствия
* `R.dimen.threads_welcome_screen_subtitle` - размер шрифта в подзагаловке приветствия
* `R.dimen.threads_welcome_logo_width` - ресурс для настройки ширины приветственного лого (3.7.2+)
* `R.dimen.threads_welcome_logo_height` - ресурс для настройки высоты приветственного лого (3.7.2+)

#### Заголовок экрана чата (Toolbar)
* `R.string.threads_contact_center` - текст в тулбаре, когда нет активной беседы или собеседник отключился от неё (умол. "Контакт центр")
* `R.string.threads_searching_operator` - текст в тулбаре во время поиска оператора (умол. "Поиск оператора...")
* `R.string.threads_operator_subtitle` - текст в тулбаре после подключения оператора (умол. "Оператор")
* `R.string.threads_unknown_operator` - текст в тулбаре после подключения оператора, если имя оператора неизвестно (умол. "Неизвестный")
* `R.color.threads_chat_toolbar` - цвет тулбара на экранах чата, выбора фотографии из галереи, списка вложений и цвет заголовка в диалоге “быстрого ответа”, открываемого из пуш-уведомления
* `R.color.threads_chat_toolbar_context_menu` - цвет тулбара, когда активны кнопки скопировать/цитировать (3.7.2+)
* `R.color.threads_chat_toolbar_text` - цвет текстовых лейблов и иконок тулбара на экранах чата, списка вложений, профиля консультанта и цвет текста заголовка в диалоге “быстрого ответа”, открываемого из пуш-уведомления
* `R.color.threads_chat_status_bar` - цвет статус-бара экранов чата, списка вложений и цвет статус-бара при отображении диалога “быстрого ответа”, открываемого из пуш-уведомления
* `R.color.threads_chat_toolbar_menu_item` - цвет текста выпадающего меню тулбара (OverflowMenu)
* `R.color.threads_chat_toolbar_hint` - цвет подсказки в поиске тулбара

#### Основная область чата
* `R.color.threads_chat_background` - цвет фона экранов чата, профиля консультанта и диалога “быстрого ответа” (не касается экранов галереи изображений и камеры)
* `R.color.threads_chat_highlighting` - цвет подсветки сообщений
* `R.color.threads_chat_incoming_message_bubble` - цвет “пузырьков” входящих сообщений. Также отвечает за цвет иконки файла в исходящих сообщениях
* `R.color.threads_chat_outgoing_message_bubble` - цвет “пузырьков” исходящих сообщений.
* `R.drawable.thread_incoming_bubble` - фон для сообщения оператора (лучше использовать формат 9.png, [[пример ресурса|https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/app/src/main/res/drawable-xxhdpi/alt_thread_incoming_bubble.9.png]])
* `R.drawable.thread_outgoing_bubble` - фон для сообщения клиента (лучше использовать формат 9.png, [[пример ресурса|https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/app/src/main/res/drawable-xxhdpi/alt_thread_outgoing_bubble.9.png]])
* `R.color.threads_chat_icons_tint` - цвет основных иконок чата, а также иконок файлов на экране списка файлов
* `R.color.threads_chat_connection_message` - цвет текста сообщений о тайпинге оператора, запроса на завершение треда, непрочитанных сообщениях; цвет подзаголовока даты на экранах чата и списка вложений 
* `R.color.threads_chat_system_message` - цвет текста опросов о качестве обслуживания
* `R.color.threads_icon_and_separators_color` - цвет разделителей запросов на завершение треда и опросов о качестве обслуживания
* `R.drawable.threads_operator_avatar_placeholder` - аватар оператора, у которого нет аватара (или в случае ошибки его получения с сервера)
* `R.dimen.threads_operator_photo_size` - размер аватара оператора для обычных сообщений (по умол. 40dp). Чтобы не показывать аватар - укажите здесь размер 0. Отдельного параметра "не показывать аватар" нет.
* `R.dimen.threads_system_operator_photo_size` - размер аватара оператора для сообщений о том, что оператор пишет сообщение (по умол. 40dp).  Чтобы не показывать аватар - укажите здесь размер 0. Отдельного параметра "не показывать аватар" нет.
* `R.drawable.threads_image_placeholder` - изображение-заглушка для изображений, которые не удалось загрузить
* `R.array.threads_swipe_refresh_colors` - цвета прогресс-анимации SwipeRefreshLayout (3.7.2+)

#### Статусы доставки сообщений
* `R.color.threads_incoming_message_text` - цвет шрифта входящих сообщений
* `R.color.threads_outgoing_message_text` - цвет шрифта исходящих сообщений
* `R.color.threads_operator_message_timestamp` - цвет времени сообщений оператора
* `R.color.threads_user_message_timestamp` - цвет времени сообщений клиента
* `R.color.threads_outgoing_message_time` - цвет времени в исходящих сообщениях с изображением
* `R.color.threads_outgoing_time_underlay` - цвет подложки под временем в исходящих сообщениях с изображением
* `R.color.threads_incoming_message_time` - цвет времени во входящих сообщениях с изображением
* `R.color.threads_incoming_time_underlay` - цвет подложки под временем во входящих сообщениях с изображением
* `R.color.threads_outgoing_message_sent_icon` - цвет иконки статуса "Отправлено" (галочка) на сообщении клиента
* `R.color.threads_outgoing_message_received_icon` - цвет иконки статуса "Прочитано" (двойная галочка) на сообщении клиента
* `R.color.threads_outgoing_message_not_send_icon` - цвет иконки статуса "Не отправлено" на сообщении клиента
* `R.color.threads_outgoing_message_image_sent_icon` - цвет иконки статуса "Отправлено" (галочка) на сообщении с изображением
* `R.color.threads_outgoing_message_image_received_icon` - цвет иконки статуса "Прочитано" (двойная галочка) на сообщении с изображением
* `R.color.threads_outgoing_message_image_not_send_icon` - цвет иконки статуса "Не отправлено" на сообщении  с изображением
* `R.drawable.threads_message_sent` - иконка статуса "Отправлено" (галочка) на сообщении клиента
* `R.drawable.threads_message_received` - иконка статуса "Прочитано" (двойная галочка) на сообщении клиента
* `R.drawable.threads_message_waiting` - иконка статуса "Не отправлено" на сообщении клиента
* `R.drawable.threads_message_image_sent` - иконка статуса "Отправлено" (галочка) на сообщении с изображением
* `R.drawable.threads_image_message_received` - иконка статуса "Прочитано" (двойная галочка) на сообщении с изображением
* `R.drawable.threads_message_image_waiting` - иконка статуса "Не отправлено" на сообщении с изображением
* `R.drawable.timestamp_incoming_underlayer` - бэкграунд подложки под временем на входящем сообщении с изображением
* `R.drawable.timestamp_outgoing_underlayer` - бэкграунд подложки под временем на исходящем сообщении с изображением

#### Экран списка вложений
* `R.color.threads_files_medias_screen_background` - цвет фона экрана списка вложений
* `R.color.threads_files_list` - цвет текста на экране списка вложений

### Экран просмотра изображений
* `R.color.threads_attachments_toolbar_background"- цвет тулбара
* `R.color.threads_attachments_toolbar_text" - цвет текста в тулбаре
* `R.color.threads_attachments_background` - цвет фон
* `R.color.threads_attachments_author_text_color` - цвет автора
* `R.color.threads_attachments_date_text_color` - цвет даты
* `R.dimen.threads_attachments_author_text_size` - размерш шрифта автора
* `R.dimen.threads_attachments_date_text_size` - размер шрифта даты

#### Кнопка прокрутки чата к последнему сообщению и индикатор непрочитанных сообщений
* `R.drawable.threads_scroll_down_btn_back` - ресурс был удалён (нужно использовать новые ресуры threads_scroll_down_*) (удалён в 3.7.2)

* `R.drawable.threads_scroll_down_icon` - ресурс для настройки иконки кнопки "вернуться к концу переписки" (3.7.2+)
* `R.drawable.threads_scroll_down_background` - ресурс для настройки бэкграунда кнопки "вернуться к концу переписки" (3.7.2+)
* `R.dimen.threads_scroll_down_button_width` - ресурс для настройки ширины кнопки "вернуться к концу переписки" (3.7.2+)
* `R.dimen.threads_scroll_down_button_height` - ресурс для настройки высоты кнопки "вернуться к концу переписки" (3.7.2+)
* `R.dimen.threads_scroll_down_button_margin` - ресурс для настройки отступа от края кнопки "вернуться к концу переписки" (3.7.2+)
* `R.dimen.threads_scroll_down_button_elevation` - ресурс для настройки elevation кнопки "вернуться к концу переписки" (3.7.2+)

* `R.color.threads_chat_unread_msg_sticker_background` - цвет индикатора о непрочитанных сообщениях
* `R.color.threads_chat_unread_msg_count_text` - цвет текста на индикаторе о непрочитанных сообщениях

#### Поле ввода сообщения
* `R.color.threads_input_hint` - цвет текста подсказок в виджетах ввода текста
* `R.color.threads_input_background` - цвет фона поля ввода текста
* `R.color.threads_input_text` - цвет шрифта поля ввода сообщения
* `R.drawable.threads_ic_attachment_button` - иконка кнопки прикрепления файлов
* `R.drawable.threads_ic_send_button` - иконка кнопки отправки сообщений
* `R.string.threads_input_hint` - подсказка в поле ввода сообщения
* `R.dimen.threads_input_height` - высота поля ввода сообщения
* `R.drawable.threads_chat_input_background` - фон поля ввода сообщения

#### Пуш нотификации
* `R.drawable.default_push_icon` - дефолтная иконка в пуш-сообщении. В случае если сообщение не содержит изображения собеседника - это будет большая иконка, в случае если сообщение его содержит - маленькая круглая иконка в нижнем правом углу аватара собеседника
* `R.string.threads_push_title` - текст заголовка пуш сообщений
* `R.color.threads_push_background` - цвет подложки под иконкой в уведомлении в шторке (пуш-сообщения)
* `R.color.nougat_push_accent` - цвет заголовка и иконки в заголовке в пуш сообщения для android N
* `R.color.threads_quick_reply_message_background` - цвет фона входящего сообщения в быстром ответе, по умолчанию = `R.color.threads_chat_incoming_message_bubble`
* `R.color.threads_quick_reply_message_text_color` - цвет текста входящего сообщения в быстром ответе , по умолчанию = `R.color.threads_incoming_message_text` 

#### Запрос на досрочное завершение чата
* `R.string.threads_request_to_resolve_thread` - основной текст, который выводится при отображении запроса на досрочное завершение чата
* `R.string.threads_request_to_resolve_thread_close` - текст на кнопке согласия с досрочным завершением чата (завершить консультацию)
* `R.string.threads_request_to_resolve_thread_open` - текст на кнопке отказа от досрочного завершения чата (продолжить консультацию)

#### Опросы
* `R.drawable.threads_binary_survey_like_unselected` - Иконка бинарного опроса для положительного не выбранного ответа
* `R.drawable.threads_binary_survey_like_selected` - Иконка бинарного опроса для положительного выбранного ответа
* `R.drawable.threads_binary_survey_dislike_unselected` - Иконка бинарного опроса для отрицательного не выбранного ответа
* `R.drawable.threads_binary_survey_dislike_selected` - Иконка бинарного опроса для отрицательного выбранного ответа
* `R.drawable.threads_options_survey_unselected` - Иконка небинарного опроса для невыбранного ответа (напр, пустая звездочка)
* `R.drawable.threads_options_survey_selected` - Иконка небинарного опроса для выбранного ответа (напр, звездочка с заливкой)
* `R.color.threads_survey_selected_icon_tint` - Цветовой фильтр на иконку выбранного ответа (касается и бинарного и не бинарного опросов)
* `R.color.threads_survey_unselected_icon_tint` - Цветовой фильтр на иконку невыбранного ответа (касается и бинарного и не бинарного опросов)
* `R.color.threads_survey_choices_text` - Цвет текста ответов на опрос досрочного завершения

#### Сообщения о расписании (доступность чата)
* `R.drawable.threads_schedule_icon` - иконка сообщения о расписании
* `R.color.threads_schedule_text` - цвет текста в сообщении о расписании

#### Системные сообщения
* `R.color.threads_system_message_text_size` - размер шрифта системных уведомлений
* `R.color.threads_chat_new_system_message` - цвет текста системных уведомлений
* `R.dimen.threads_system_message_left_right_padding` - паддинг в начале и конце уведомления
* `R.color.threads_system_message_link` - цвет ссылок в системных уведомлениях

#### Кастомизация голосовых сообщений (3.8.0+)

##### Для управления стилями кнопок воспроизведения голосовых сообщений были добавлены следующие атрибуты:

* R.drawable.threads_voice_message_play - иконка кнопки воспроизведения
* R.drawable.threads_voice_message_pause - иконка кнопки паузы
* R.color.threads_incoming_play_pause_button - цвет иконки воспроизведения/паузы сообщения оператора
* R.color.threads_outgoing_play_pause_button - цвет иконки воспроизведения/паузы сообщения пользователя
* R.color.threads_preview_play_pause_button - цвет иконки воспроизведения/паузы превью-сообщения

##### Для управления стилем кнопки записи голосовых сообщений были добавлены следующие атрибуты:

* R.drawable.threads_record_button_icon - иконка кнопки записи голосового сообщения
* R.drawable.threads_record_button_small_mic - иконка мигающего микрофона
* R.color.threads_record_button_background - цвет бэкграунда кнопки записи голосового сообщения
* R.color.threads_record_button_icon - цвет иконки кнопки записи голосового сообщения
* R.color.threads_record_button_small_mic - цвет иконки мигающей иконки микрофона

##### Для управления стилями слайдеров (которые управляют воспроизведением голосовых сообщений) были добавлены три стиля: 

* ThemeOverlay.ChatCenter.Slider.User - стиль слайдера сообщения пользователя
* ThemeOverlay.ChatCenter.Slider.Consult - стиль слайдера сообщения оператора
* ThemeOverlay.ChatCenter.Slider.Preview - стиль слайдера превью-сообщения (перед отправкой сообщения)

#### Другое
* `R.string.threads_channel_name` - ресурс для настройки названия канала, в который отправляются уведомления библиотеки (3.7.2+)