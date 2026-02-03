# Sending a Message
- You can share links/messages from popular (supported) websites directly to whatsit. 
- YouTube is one such website. You can share links from YouTube, choose `Share via Whatsapp` and it opens directly with whatsit.

# Protocol
- The desktop file specifies `Exec=/usr/bin/whatsit %u`, which means that one single URL may be passed to the app as an argument.
- `MimeType=x-scheme-handler/whatsapp;x-scheme-handler/whatsit;` indicates to KDE Plasma that this app handles links of a certain type and can be used to open such links.
- The above line in the desktop file indicates that `whatsapp://` and `whatsit://` links are handled by whatsit.
- Whatsapp links are redirected by your browser (if permitted) to the app.

# Command-line
- You may start whatsit with a command-line argument (For dev purposes) - a valid whatsapp/send link.
- `$ whatsit '<URL>'` will open the send dialog if the URL is valid.
- The app checks whether the host is `web.whatsapp.com` and whether it is a send link.
- Example valid URL: 

`https://web.whatsapp.com/send/?text=https%3A%2F%2Fyoutu.be&type=custom_url&app_absent=0`.
- Typing 

```$ whatsit 'https://web.whatsapp.com/send/?text=https%3A%2F%2Fyoutu.be&type=custom_url&app_absent=0'```

in your terminal will open a share dialog that lets you send a link to open YouTube.

> [!NOTE]
> The only urls in cli-args parsed by the app is the send-URLs mentioned above.