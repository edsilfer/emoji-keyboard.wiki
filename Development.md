# Table of Contents
* [Obtaining the library](#get-library)
* [Telegram Panel](#telegram-panel)
* [WhatsApp Panel](#whatsapp-panel)
* [Emoji Layout](#emoji-layout)

# <a name="get-library"></a>Obtaining the library
Android Emoji Library is currently available in JCenter. Use the follow snippet in your gradle.build in order to have it on your project:

```
dependencies {
    compile 'br.com.instachat:emoji-library:0.0.1'
}
```

# <a name="emoji-layout"></a>Emoji Layout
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