# Contributing to Ayame Noises

Thanks for helping out! Adding a new voice is the easiest way to start, but bug fixes and ideas are welcome too.

## Send a change

1. Fork this repository and clone your fork.
2. Make your change.
3. [Test it in Chrome](#test-your-change).
4. Commit and push it, then open a pull request.
5. Wait for me to review it.

## Add a new voice

1. **Add the sound.** Put it in the `media/sound` folder and name it with the next number. If the last file there is `ayamenoise58.mp3`, name yours `ayamenoise59.mp3`. It has to be an MP3 file. You can leave its metadata in or remove it.
2. **Add the caption.** In `popup.js`, add a short description at the **end** of the `text` list. Don't forget the comma after the caption before it:

   ```js
           "UWA x3",
           "WAHHH",
           "Your caption"
       ];
   ```

3. **Update the count.** Raise the voice count in `README.md` by one.

Please don't change the order of the existing captions. A caption's place in the list decides which sound it goes with, so moving one gives other voices the wrong caption.

Captions are plain text, so HTML won't work in them. Japanese is fine, but a rare kanji may show in a different font.

## Test your change

1. Go to `chrome://extensions` and turn on developer mode.
2. Click **Load unpacked** and select your copy of this repository. If you also have the Chrome Web Store version, turn it off while you test so you don't mix them up.
3. Click the Ayame icon to play a voice.

Voices are picked at random. To hear yours right away, temporarily replace the `randomInt` line in `popup.js` with your number, and change it back before you commit:

```js
const randomInt = 59;
```

If the popup says "Failed to load audio file!", check the file's name and number, and that it really is an MP3.

## Keep everything inside the extension

Ayame Noises asks for no permissions and loads nothing from the internet. Fonts, images and sounds have to be files in this repository, because the extension blocks anything from other sites. If your idea needs a permission or something online, please open an issue first.

## Credit

If your change is accepted, you'll be credited in the README. If you don't want that, say so in your pull request, and your name will be listed as a random number.

## Security problems

Please don't open an issue for these. [SECURITY.md](SECURITY.md) explains how to report them privately.
