# Chat Lock: a PIN for one chat, not for the whole app

You hand someone your phone to show a photo, and every chat comes with it. Telegram's passcode locks the whole app or
nothing. Chat Lock locks only the chats you pick, behind a PIN of their own. A locked chat stays in the list, where you
expect it, but its messages are dust until you open it.

▶️ [Watch the demo](demo.mp4) (0:20)

![A locked chat in the list, its PIN, and the messages coming out of the photo](screenshots/preview.png)

Working code for **Telegram for Android**, as one patch on the official source. The iPhone around the demo is only a frame:
the app in it is the Android app.

## Demo

Maya has told you a secret. A long press on her picture opens the chat's Lock Settings, and **Chat Lock** is turned on with
the PIN. Holding the back button sends the messages into her photo as dust, and the chat is locked. Her next message is
only dust in the chat list. A tap on the chat asks for the PIN; the photo flies to its place in the chat and the messages
pour out of it, the new one last.

## What it does

### 1. Lock a chat

**Privacy and Security → Chat Lock** creates the PIN, 4 to 6 digits as you like, and picks the chats. In a chat, a long
press on its picture in the header opens its own Lock Settings.

### 2. Open it

Tap the chat. A popup shows its photo with a small lock, and a dot for each digit you type; the last one checks the PIN.
If it is right, the lock opens, the photo flies to its place in the chat's header, and the messages pour out of it. If
not, the dots and the lock turn red. A fingerprint opens it as well, if you turn that on.

### 3. Lock it again

Hold the back button. A ring fills around the chat's photo, the messages go back into it as dust, and the photo turns
into a lock that snaps shut. A chat you only leave locks by itself: at once, or after 1 minute, 5 minutes, 1 hour or
5 hours.

### 4. Everywhere else

- With **Hide Message Previews**, on by default, a locked chat is spoiler dust in the chat list and "Locked chat" in
  notifications and widgets. The dust has one width for every message, so it says nothing about what is under it.
- Notifications, links, shares, search results, bubbles, the profile and its shared media all ask for the PIN first. The
  chat isn't created before the PIN is right, so nothing is marked as read.
- Replies from a notification, a watch or a car are refused for a locked chat.
- On Android 13 and later, the recent apps screen shows no content of a locked chat.
- **Forgot PIN?** asks for the Telegram cloud password, checked by the server. The chats stay locked while you set a
  new PIN.

## How it works

- **On the device only.** Nobody in the chat is told, and the server isn't either. The PIN is kept as a salted PBKDF2
  hash. After five wrong tries each next one waits longer, as with Telegram's passcode.
- **One gate.** `ChatLockGate` stands in `ActionBarLayout.presentFragment` and `addFragmentToStack`, where every way into
  a chat ends, so a new entry point is covered without new code.
- **Decisions apart from Android.** `ChatLockState` holds the PIN, the locked chats and the timing without any Android
  class, and has 31 unit tests.
- **Telegram's own parts.** The popup is a `BottomSheet`, colors come from the theme, dark theme included, and the dust
  in the list is the spoiler effect. The motion turns off with animations or with the dust effect in Power Saving.
- **The demo build.** The demo is the same code in a separate build with made-up chats and no internet permission, so
  no real data can be in it. It was recorded on an Android emulator with the app's clock slowed down, and sped up again in
  the cut, which plays the messages' dust slower than the app does. The status bar, the touch rings and the phone are drawn
  around it. Two changes that the app makes at once are eased in the cut: a chat with a new message going to the top of the
  list, and the chat appearing behind the PIN's popup.

It locks the screen, not the storage: messages stay in Telegram's local database as they are today, as with the app's
passcode.

## Applying the change

`changes.patch` is the difference from [DrKLO/Telegram](https://github.com/DrKLO/Telegram) at commit `4a0740dc`
(13.4.6, build 7421): 45 files, +5697 −14. From a checkout of that commit:

```
git apply --check changes.patch
git apply changes.patch
```

Then build as Telegram's README describes. No new dependency and no new permission.

| Where | What |
| --- | --- |
| `TMessagesProj/src/main/java/org/telegram/ui/ChatLock/` | The feature, with a README on its behavior and each file |
| `ActionBarLayout`, `BaseFragment`, `LaunchActivity` | The gate, and locking when Telegram goes to the background |
| `ChatActivity` | Holding back, and the messages' dust |
| `DialogCell`, `NotificationsController`, the widgets, the search adapters | Hidden previews |
| `PrivacySettingsActivity` | The Chat Lock row |
| `TMessagesProj/src/test/java/org/telegram/ui/ChatLock/` | The unit tests |

## Limitations

- Locked chats live on one device; another phone or the desktop app doesn't know about them.
- Without a cloud password, a forgotten PIN is cleared only by logging out of the accounts with locked chats.
- The new text is in English only.

## License

GPL v2, as Telegram for Android.
