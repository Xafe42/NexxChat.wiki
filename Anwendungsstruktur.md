🏦 Anwendungsstruktur (Stand 28.11.2025)

 lib/
 ├─ apps/
 │   ├─ flutter-tetris/
 │   │    ├─ gamer/
 │   │    ├─ generated/
 │   │    ├─ l10n/
 │   │    ├─ material/
 │   │    ├─ panel/
 │   │    ├─ constants.dart
 │   │    ├─ embedded_tetris.dart
 │   │    ├─ mobile_controls.dart
 │   │    └─ tetris_fullscreen.dart
 │   │
 │   ├─ event_app.dart
 │   └─ hello_app.dart
 │
 ├─ core/
 │   ├─ commands/
 │   │    └─ command_router.dart
 │   │
 │   ├─ models/
 │   │    ├─ attachment.dart
 │   │    ├─ chat_command.dart
 │   │    └─ message.dart
 │   │
 │   ├─ services/
 │        ├─ chat_service.dart
 │        └─ chat_theme.dart
 │
 ├─ Screens/
 │   ├─ chat_home_screen.dart
 │   ├─ chat_screen.dart
 │   ├─ create_group_screen.dart
 │   ├─ create_group_screen.alt.dart
 │   ├─ image_bot_screen.dart
 │   ├─ image_bot_screen_huggingface.dart
 │   ├─ image_bot_screen_pollination.dart
 │   ├─ people_screen.dart
 │   ├─ private_chat_screen.dart
 │   ├─ registration_screen.dart
 │   ├─ SearchUsersScreen.dart
 │   ├─ settings_screen.dart
 │   ├─ signin_screen.dart
 │   ├─ support_bot_screen.dart
 │   ├─ TetrisFullScreenPage.dart
 │   └─ welcome_screens.dart
 │
 ├─ widgets/
 │   ├─ ai_huggingface.dart
 │   ├─ ai_preview.dart
 │   ├─ event_card.dart
 │   ├─ event_preview.dart
 │   ├─ hello_preview.dart
 │   ├─ huggingface_api.dart
 │   ├─ message_stream_builder.dart
 │   ├─ my_button.dart
 │   ├─ reaction_picker.dart
 │   ├─ tetris_container.dart
 │   ├─ tetris_flutter_preview.dart
 │   ├─ tetris_preview.dart
 │   ├─ firebase_options.dart
 │   ├─ main.dart
 │   └─ theme_notifier.dart
 │
 └─ main.dart`