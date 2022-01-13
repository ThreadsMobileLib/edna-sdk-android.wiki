#### Chat behavior customization
You can customize chat behavior using `ChatStyle` methods:
* `showChatBackButton(boolean showBackButton)` - Toolbar back button visibility, default value `false`
* `setShowConsultSearching(boolean show)` - consultant searching spinner visibility, default value `false`
* `setCanShowSpecialistInfo(boolean show)` - consultant avatar is clickable, default value `true`
* `setUseExternalCameraApp(boolean useExternal)` - navigate user to external Camera app, default value `false`
* `setScrollChatToEndIfUserTyping(boolean scroll)` - if this flag is set to true chat scrolls to the newest message when keyboard appears; if this flag is set to false chat stays at the current position when keyboard appears, default value `false`
* `setChatSubtitleShowConsultOrgUnit(boolean enabled)` - show consultant organization unit, default value `false`

* `setSelfieEnabled(boolean enabled)` - selfie button availability, default value `false`
* `setIncomingMarkdownConfiguration(MarkdownConfiguration incoming)` - incoming markdown message style configuration
* `setInputEnabledDuringQuickReplies(boolean inputEnabledDuringQuickReplies)` - input EditText is enabled when quick replies dialog is visible, default value `false`

## Font configuration
You can customize fonts using `ChatStyle` methods. `path` parameter is a path to a required font located in `assets` folder - i.e., `“fonts/font_name.ttf”`.
* `setDefaultFontBold(String path)` - general chat Bold font 
* `setDefaultFontLight(String path)` - general chat Light font
* `setDefaultFontRegular(String path)` - general chat Regular font
* `setToolbarTitleFont(String path)` - Toolbar title font
* `setToolbarSubtitleFont(String path)` - Toolbar subtitle font
* `setPlaceholderTitleFont(String path)` - welcome screen title font (empty chat history)
* `setPlaceholderSubtitleFont(String path)` -  welcome screen subtitle font (empty chat history)
* `setInputQuotedMessageAuthorFont(String path)` - quoted message preview author name font
* `setInputQuotedMessageFont(String path)` - quoted message preview text font
* `setBubbleMessageFont(String path)` - message text font
* `setBubbleTimeFont(String path)` - message timestamp font
* `setQuoteAuthorFont(String path)` - quoted message author name font
* `setQuoteMessageFont(String path)` - quoted message text font
* `setQuoteTimeFont(String path)` - quoted message timestamp font
* `setMessageHeaderFont(String path)` - message date header font (header that separates days in chat history)
* `setSpecialistConnectTitleFont(String path)` - connection message consultant name font
* `setSpecialistConnectSubtitleFont(String path)` - connection message text font
* `setTypingFont(String path)` - consultant typing font
* `setScheduleAlertFont(String path)` - chat unavailable message font
* `setInputTextFont(String path)` - input EditText font
* `setSystemMessageFont(String path)` - system message font


## Resource customization  
See also [[Visual layout]]

Resource list:

### Main chat screen

#### Welcome screen (empty chat history)
* `R.drawable.threads_welcome_logo` - welcome logo
* `R.string.threads_welcome_screen_title_text` - welcome screen title
* `R.string.threads_welcome_screen_subtitle_text` - welcome screen subtitle
* `R.color.threads_welcome_screen_title` - welcome screen title color
* `R.color.threads_welcome_screen_subtitle` - welcome screen subtitle color
* `R.dimen.threads_welcome_screen_title` - welcome screen title text size
* `R.dimen.threads_welcome_screen_subtitle` - welcome screen subtitle text size
* `R.dimen.threads_welcome_logo_width` - welcome logo width (3.7.2+)
* `R.dimen.threads_welcome_logo_height` - welcome logo height (3.7.2+)

#### Toolbar
* `R.string.threads_contact_center` - Toolbar title when there is no active thread (default value "Contact center")
* `R.bool.threads_chat_fixed_chat_title` - setting that allows you to set default text in Toolbar regardless of the chat state (3.8.7+)
* `R.string.threads_searching_operator` - Toolbar title when consultant search is in progress (default value "Searching operator...")
* `R.string.threads_unknown_operator` - Toolbar title when consultant joined, if consultant name is unknown (default value "Unknown")
* `R.string.threads_operator_subtitle` - Toolbar subtitle when consultant joined, if organization unit is unknown or hidden (default value "Operator")
* `R.color.threads_chat_toolbar` - Toolbar color that is used on Chat screen, Gallery screen, Files and media screen as well as Quick answer dialog header background color (that is shown after push notification tap).
* `R.color.threads_chat_toolbar_context_menu` - context menu Toolbar color (quote/copy buttons are active) (3.7.2+)
* `R.color.threads_chat_toolbar_text` - Toolbar text color that is used on Chat screen, Consultant Info screen, Files and Media screen as well as Quick answer dialog header text color (that is shown after push notification tap)
* `R.color.threads_chat_status_bar` - Status bar color that is used on Chat screen, Files and media screen as well as status bar color when Quick answer dialog is shown
* `R.bool.threads_chat_is_light_status_bar` - true, if status bar is light, otherwise false (light status bar has dark icons and vice versa). Default value is false. Corresponds to View.SYSTEM_UI_FLAG_LIGHT_STATUS_BAR (3.8.5+)
* `R.color.threads_chat_toolbar_menu_item` - OverflowMenu text color
* `R.color.threads_chat_toolbar_hint` - Toolbar hint text color

#### Chat layout
* `R.color.threads_chat_background` - background color that is used on Chat screen, Consultant Info screen as well as Quick answer dialog background color (doesn't affect Gallery and Camera screens)
* `R.color.threads_chat_highlighting` - message highlight color
* `R.color.threads_chat_incoming_message_bubble` - incoming message bubble color. Also affects outgoing message file icon color
* `R.color.threads_chat_outgoing_message_bubble` - outgoing message bubble color.
* `R.drawable.thread_incoming_bubble` - incoming message background (it is advised to use 9.png format, [[example resource|https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/app/src/main/res/drawable-xxhdpi/alt_thread_incoming_bubble.9.png]])
* `R.drawable.thread_outgoing_bubble` - outgoing message background (it is advised to use 9.png format, [[example resource|https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/app/src/main/res/drawable-xxhdpi/alt_thread_outgoing_bubble.9.png]])
* `R.color.threads_chat_icons_tint` - chat icon color (also affects file icon color on Files and Media screen)
* `R.color.threads_chat_connection_message` - affects consultant typing text color, thread resolution request text color, unread messages text color, date header text color (Chat screen and Files and Media screen)  
* `R.color.threads_chat_system_message` - survey text color
* `R.color.threads_icon_and_separators_color` - affects survey divider and thread resolution request divider colors
* `R.drawable.threads_operator_avatar_placeholder` - avatar placeholder (used when consultant doesn't have avatar or SDK failed to download avatar) (starting with 3.8.6 vector drawables can be used)
* `R.dimen.threads_operator_photo_size` - consultant message avatar size (default value 40dp). You can set value to 0 if you want to hide avatar. There is no additional param to control avatar visibility.
* `R.dimen.threads_system_operator_photo_size` - consultant typing message avatar size (default value 40dp). You can set value to 0 if you want to hide avatar. There is no additional param to control avatar visibility.
* `R.drawable.threads_image_placeholder` - image placeholder (used when SDK failed to download image)
* `R.array.threads_swipe_refresh_colors` - SwipeRefreshLayout progress indicator colors (3.7.2+)
* `R.color.threads_consult_searching_progress_color` - progress loader color

#### Message body
* `R.color.threads_incoming_message_text` - incoming message text color
* `R.color.threads_outgoing_message_text` - outgoing message text color
* `R.color.threads_operator_message_timestamp` - incoming message timestamp text color
* `R.color.threads_user_message_timestamp` - outgoing message timestamp text color
* `R.color.threads_outgoing_message_time` - outgoing image message timestamp text color
* `R.color.threads_outgoing_time_underlay` - outgoing image message timestamp background color
* `R.color.threads_incoming_message_time` - incoming image message timestamp text color
* `R.color.threads_incoming_time_underlay` - incoming image message timestamp background color
* `R.color.threads_outgoing_message_sent_icon` - outgoing message status "Sent"(check mark) icon color
* `R.color.threads_outgoing_message_received_icon` - outgoing message status "Read"(double check mark) icon color
* `R.color.threads_outgoing_message_not_send_icon` - outgoing message status "Not sent" icon color
* `R.color.threads_outgoing_message_image_sent_icon` - outgoing image message status "Sent"(check mark) icon color
* `R.color.threads_outgoing_message_image_received_icon` - outgoing image message status "Read"(double check mark) icon color
* `R.color.threads_outgoing_message_image_not_send_icon` - outgoing image message status "Not sent" icon color
* `R.drawable.threads_message_sent` - outgoing message status "Sent"(check mark) icon
* `R.drawable.threads_message_received` - outgoing message status "Read"(double check mark) icon
* `R.drawable.threads_message_waiting` - outgoing message status "Not sent" icon
* `R.drawable.threads_message_image_sent` - outgoing image message status "Sent"(check mark) icon
* `R.drawable.threads_image_message_received` - outgoing image message status "Read"(double check mark) icon
* `R.drawable.threads_message_image_waiting` - outgoing image message status "Not sent" icon
* `R.drawable.timestamp_incoming_underlayer` - incoming image message timestamp background
* `R.drawable.timestamp_outgoing_underlayer` - outgoing image message timestamp background

#### Files and Media screen
* `R.color.threads_files_medias_screen_background` - Files and Media screen background color
* `R.color.threads_files_list` - Files and Media screen text color

### Images screen
* `R.color.threads_attachments_toolbar_background"- toolbar color
* `R.color.threads_attachments_toolbar_text" - toolbar text and icon color
* `R.color.threads_attachments_background` - Images screen background color
* `R.color.threads_attachments_author_text_color` - sender name text color
* `R.color.threads_attachments_date_text_color` - date text color
* `R.dimen.threads_attachments_author_text_size` - sender name text size
* `R.dimen.threads_attachments_date_text_size` - date text size

#### Scroll down button (navigates user to the most recent messages) and unread message counter badge
* `R.drawable.threads_scroll_down_btn_back` - resource was removed (was replaced with threads_scroll_down_* resources) (removed in 3.7.2)

* `R.drawable.threads_scroll_down_icon` - scroll down button icon (3.7.2+)
* `R.drawable.threads_scroll_down_background` - scroll down button background (3.7.2+)
* `R.dimen.threads_scroll_down_button_width` - scroll down button width (3.7.2+)
* `R.dimen.threads_scroll_down_button_height` - scroll down button height (3.7.2+)
* `R.dimen.threads_scroll_down_button_margin` - scroll down button margin (3.7.2+)
* `R.dimen.threads_scroll_down_button_elevation` - scroll down button elevation (3.7.2+)

* `R.color.threads_chat_unread_msg_sticker_background` - unread message counter badge color
* `R.color.threads_chat_unread_msg_count_text` - unread message counter badge text color

#### User message input layout
* `R.color.threads_input_background` - input layout background
* `R.drawable.threads_ic_attachment_button` - attachment button icon
* `R.drawable.threads_ic_send_button` - send button icon
* `R.color.threads_input_text` - EditText color
* `R.color.threads_input_hint` - EditText hint color
* `R.string.threads_input_hint` - EditText hint
* `R.dimen.threads_input_height` - EditText height
* `R.drawable.threads_chat_input_background` - EditText background

#### Push notifications
* `R.drawable.default_push_icon` - push notification icon. If push notification doesn't contain consultant avatar this icon is going to be used as a main push notification image, otherwise it is going to be used as a small icon in the right bottom of consultant avatar
* `R.string.threads_push_title` - push notification title text
* `R.color.threads_push_background` - push notification icon background
* `R.color.threads_nougat_push_accent` - push notification text and icon color для Android N and newer
* `R.color.threads_notification_quick_reply_message_background` - quick answer incoming message background color (default value `R.color.threads_chat_incoming_message_bubble`)
* `R.color.threads_notification_quick_reply_message_text_color` - quick answer incoming message text color (default value `R.color.threads_incoming_message_text`)

#### Thread resolution request
* `R.string.threads_request_to_resolve_thread` - thread resolution request text
* `R.string.threads_request_to_resolve_thread_close` - confirmation button (if user wants to finish conversation)
* `R.string.threads_request_to_resolve_thread_open` - cancel button (if user wants to continue conversation)
* `R.color.threads_survey_choices_text` - confirmation and cancel button text color

#### Survey
* `R.drawable.threads_binary_survey_like_unselected` - binary survey positive reply unselected icon
* `R.drawable.threads_binary_survey_like_selected` - binary survey positive reply selected icon
* `R.drawable.threads_binary_survey_dislike_unselected` - binary survey negative reply unselected icon
* `R.drawable.threads_binary_survey_dislike_selected` - binary survey negative reply selected icon
* `R.drawable.threads_options_survey_unselected` - rating survey reply unselected icon (i.e., outlined star icon)
* `R.drawable.threads_options_survey_selected` - rating survey reply selected icon(i.e., filled star icon)
* `R.color.threads_survey_selected_icon_tint` - selected icon tint (affects both binary and rating survey icons)
* `R.color.threads_survey_unselected_icon_tint` - unselected icon tint (affects both binary and rating survey icons)
*  `ChatStyle.surveyCompletionDelay` - зsurvey completion delay in milliseconds, within which the evaluation can be changed. By default, 2,000. It is configurable in `ChatStyleBuilder.setSurveyStyle`

#### Schedule message (chat availability info)
* `R.drawable.threads_schedule_icon` - schedule icon
* `R.color.threads_schedule_text` - schedule text color

#### System messages
* `R.color.threads_system_message_text_size` - system message text size
* `R.color.threads_chat_new_system_message` - system message text color
* `R.dimen.threads_system_message_left_right_padding` - system message left and right padding
* `R.color.threads_system_message_link` - system message link text color

#### Voice message (3.8.0+)

##### Voice message play/pause buttons:

* R.drawable.threads_voice_message_play - play button icon
* R.drawable.threads_voice_message_pause - pause button icon
* R.color.threads_incoming_play_pause_button - incoming message play/pause button icon color
* R.color.threads_outgoing_play_pause_button - outgoing message play/pause button icon color
* R.color.threads_preview_play_pause_button - message preview play/pause button icon color

##### Voice message record button:

* R.drawable.threads_record_button_icon - record button icon
* R.drawable.threads_record_button_small_mic - flashing microphone button icon
* R.color.threads_record_button_background - record button background color
* R.color.threads_record_button_icon - record button icon color
* R.color.threads_record_button_small_mic - flashing microphone button icon color

##### Voice message Sliders: 

* ThemeOverlay.ChatCenter.Slider.User - outgoing message Slider ThemeOverlay
* ThemeOverlay.ChatCenter.Slider.Consult - incoming message Slider ThemeOverlay
* ThemeOverlay.ChatCenter.Slider.Preview - message preview Slider ThemeOverlay

##### Quick replies (3.8.6+):

* `R.drawable.threads_quick_reply_button_background`- quick reply background
* `R.color.threads_quick_reply_text_color`- quick reply background text color

##### Empty chat state (3.8.7+):
* `R.color.threads_empty_state_background`- background color
* `R.color.threads_empty_state_progress`- spinner color
* `R.color.threads_empty_state_hint`- hint text color
* `R.string.loading`- hint text

#### Other
* `R.string.threads_channel_name` - push notification channel name used by SDK (3.7.2+)
* `R.integer.max_count_attached_images` - setting that controls the number of photos a client can select to attach to their message (3.8.7+)