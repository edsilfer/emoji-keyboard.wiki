# Table of Contents
* [Obtaining the library](#get-library)
* [Telegram Panel](#telegram-panel)
* [WhatsApp Panel](#whatsapp-panel)
* [Emoji Layout](#emoji-layout)
* [Backlog](#backlog)

# <a name="get-library"></a>Obtaining the library
Android Emoji Library is currently available in JCenter. Use the follow snippet in your gradle.build in order to have it on your project:

```
dependencies {
    compile 'br.com.instachat:emoji-library:1.0.8'
}
```

# <a name="emoji-layout"></a>Emoji Layout
It is provived the raw keyboard layout in case the developer need to take control of it. In order to access the raw keyboard, add the snippet below to your layout.xml file:

```xml
<br.com.instachat.emojilibrary.model.layout.EmojiKeyboardLayout
    android:layout_width="match_parent"
    android:layout_height="263dip"/>
```

_P.S.: 263dip is the height for the soft keyboard with suggestions bar_

In order to receive the layout feedback, it is required to have an instance of ```EmojiEditText```. Below there is a code sample of how to add it:

```xml
<br.com.instachat.emojilibrary.model.layout.EmojiEditText
    android:id="@+id/input"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Message"
    android:singleLine="true"
    android:textColor="@color/rsc_bottom_panel_accent"
    android:textSize="18dip"
    android:theme="@style/TelegramEditText"
    app:emojiSize="25dip"/>
```

By last, it is required to notice the layout whom it should provide the feedback, for that use the method ```prepareKeyboard(EmojiCompatActivity activity, EmojiEditText input)``` - (don't forget that your activity should descent of EmojiCompatActivity).

<p align="center">
<img src="https://github.com/instachat/emoji-library/blob/master/showcase/emojilayout.gif" align="center">
</p>

# <a name="telegram-panel"></a>Telegram Panel
<img src="https://github.com/instachat/emoji-library/blob/master/showcase/telegram_panel.jpg" alt="Telegram Panel" width="350px"/>

The component Telegram Panel provides an implementation of the bottom panel of Telegram application. In order to add this feature to your app, follow the steps below:

* Add the below snippet to your layout.xml file:
```xml
<br.com.instachat.emojilibrary.model.layout.TelegramPanel
     android:id="@+id/bottompanel"
     android:layout_width="match_parent"
     android:layout_height="wrap_content"
     android:layout_alignParentBottom="true"/>
```

* Make the parent activity descent from ```EmojiCompatActivity``` (which, by its turn, descents from ```AppCompatActivity```);

* Implement the interface ```TelegramPanelEventListener``` - it will provide the following methods (which are self-explanatory):

```java 
@Override
public void onAttachClicked() {
    // ATTACH ICON CLICKED
}

@Override
public void onMicClicked() {
    // MIC ICON CLICKED
}

@Override
public void onSendClicked() {
    // SEND ICON CLICKED
}
```

* Create and initialize the following member: ```private TelegramPanel mBottomPanel = new TelegramPanel(this, this);``` - passing the ```EmojiCompatActivity``` and the ```TelegramPanelEventListener```;

# <a name="whatsapp-panel"></a>Whats App Panel
<img src="https://github.com/instachat/emoji-library/blob/master/showcase/whatsapp_panel.jpg" alt="Whats AppPanel" width="350px"/>

The component Whats App Panel provides an implementation of the bottom panel of WhatsApp application. In order to add this feature to your app, follow the steps below:

* Add the below snippet to your layout.xml file:
```xml
<br.com.instachat.emojilibrary.model.layout.WhatsAppPanel
    android:id="@+id/bottompanel"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"/>
```

* Make the parent activity descent from ```EmojiCompatActivity``` (which, by its turn, descents from ```AppCompatActivity```);

* Implement the interface ```WhatsAppPanelEventListener``` - it will provide the following methods (which are self-explanatory):

```java 
@Override
public void onSendClicked() {
    // ON SEND CLICKED
}
```

* Create and initialize the following member: ```private WhatsAppPanel mBottomPanel; = new WhatsAppPanel (this, this);``` - passing the ```EmojiCompatActivity``` and the ```WhatsAppPanelEventListener```;

# <a name="backlog"></a>Backlog
 * ~~Currently the recents tab of emoji keyboard is under development and shall be soon available;~~