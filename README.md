# LynxTTS

Text to speech for Khmer, Chinese and English, on the web, iPhone and iPad.

![The LynxTTS home page](pictures/home.png)

Try it at [lynxtts.com](https://lynxtts.com) or get it on the [App Store](https://apps.apple.com/us/app/lynxtts-text-to-speech/id6810887821).

You type a script, pick a voice for each paragraph and download the audio. It has 120 voices, 36 of them in all three languages, and more than 450 users. I put it online in 2026.

<p>
  <img src="pictures/iphone-editor.webp" alt="The welcome message for a business, in the editor of the iPhone app" width="260">
  <img src="pictures/iphone-history.webp" alt="Finished recordings with their waveforms" width="260">
</p>

## How it works

![The website and the phone app talk to one server. GPU workers ask it for jobs and send the audio back](pictures/how-it-fits-together.png)

The server keeps the accounts, scripts, credits and finished audio, but it has no GPU. The speech is made on separate GPU machines, the workers. A worker asks the server for a job, makes the audio and sends it back. Because the worker always starts the connection, it can be a normal PC behind a home router with no open ports.

Each character costs one credit. Every change to a balance is a new row in the database that is never edited, which keeps a full history.

| Part | Made with |
| --- | --- |
| Website | React, TypeScript, Vite |
| Phone app | React Native, Expo, TypeScript |
| Server | FastAPI, PostgreSQL, Docker |
| Workers | Python, PyTorch and VoxCPM2, on a computer with an NVIDIA graphics card |

## Problems and fixes

| Problem | Fix |
| --- | --- |
| A worker can lose power or internet in the middle of a job | It only borrows the job for a short time and has to keep renewing it. If it stops, the job goes to another worker, and a late second copy is refused |
| Two parts of the server locked the same rows in a different order and got stuck waiting for each other | Both now lock them in the same order |
| A failed job could charge someone for nothing | Credits are held when the job is created and given back once if it fails or is cancelled |
| Very short texts came out wrong. Single words failed 7 times out of 48 | Raised the shortest length the model is allowed to make. Failures dropped to 1 out of 48 |

## Further improvements

- Release the Android app
- Calmer pacing on the voices that still read too fast

## Credits

The speech model is [VoxCPM2](https://github.com/OpenBMB/VoxCPM) by OpenBMB, under the Apache 2.0 licence. LynxTTS is the product I built around it. A friend helps with marketing and videos.

The code is private.
