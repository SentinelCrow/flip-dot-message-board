# Flip-Dot Message Board

Make your own message board, like the clicking ones in old train stations. Compose your message and watch the dots flip and the letters click into place.

**[Try it out — compose your own message](https://sentinelcrow.github.io/flip-dot-message-board/)** on the live page, which has sound. Tap **Flip The Board** to hear the clicks.

![The whole page, with the board at the top flipping from Hello World to Wilbur The Pig, and the message, animation effects, click timing and sharing controls below it](page.gif)

> "Trust me, Wilbur. People are very gullible. They'll believe anything they see in print." — EB White

This project was inspired by Charlotte 🕷 who wove beautiful messages overnight for everyone to read. 🕸

## What it does

- **Type your message.** Two lines per screen, 3 screens max. Large Letters fit 6 characters per line and Small Letters fit 12. A line on its own expands to double height.
- **Choose an effect for each line.** Single Letter brings in one letter at a time, Swift is three times faster, and Confetti lets the dots land at random until the words appear.
- **Set the click timing.** Clicks can land exactly on each flip or up to 250 milliseconds either side.
- **Share it.** Save a silent looping GIF or a video with sound.

This first version uses letters, numbers and spaces.

## How to use it

Open the [live page](https://sentinelcrow.github.io/flip-dot-message-board/) in a web browser and type your message. There is nothing to install.

To keep your own copy, download the files, keep them together in one folder, and open `index.html`.

## What each file is

| File | What it is |
| --- | --- |
| `index.html` | An html page that allows you to test and preview your animated message as you compose and design. |
| `clicks.js` | The click sounds |
| `mp4-muxer.js` | A library that puts the picture and sound together into a video |
| `page.gif` | The moving picture of the whole page above |
| `LICENSE` | The terms for using the code |

## Credits

- Shout out to [@ngruber](https://freesound.org/people/ngruber/) on Freesound for [Split Flap Display](https://freesound.org/people/ngruber/sounds/261244/) – the perfect click! The recording is in the public domain (CC0).
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy, under the MIT License. Its notice is at the top of `mp4-muxer.js`.
- Made with help from Claude.

## License

[MIT](LICENSE) © 2026 SentinelCrow
