# LynxTTS

Text to speech for Khmer, Chinese and English, on the web and iPhone.

![The LynxTTS home page](pictures/home.png)

Try it at [lynxtts.com](https://lynxtts.com) or get it on the [App Store](https://apps.apple.com/us/app/lynxtts-text-to-speech/id6810887821).

You type a script, pick a voice for each paragraph and download the audio. It has 120 voices (some speak more than one language), and more than 450 people have signed up since I put it online in 2026.

<p>
  <img src="pictures/iphone-write.jpg" alt="Writing a script in the iPhone app" width="260">
  <img src="pictures/iphone-voices.jpg" alt="Choosing a voice in the iPhone app" width="260">
</p>

## How it works

![The website and the iPhone app talk to one server, and the server gives jobs to GPU workers](pictures/how-it-fits-together.png)

The server keeps the accounts, scripts, credits and finished audio, but it has no GPU. The speech is made on separate machines I call workers. A worker asks the server for a job, makes the audio and sends it back. Because the worker always starts the connection, it can be a normal PC behind a home router with no open ports.

Each character costs one credit. Every change to a balance is a new row in the database that is never edited, so I can always trace where credits went.

| Part | Made with |
| --- | --- |
| Website | React, TypeScript, Vite |
| Server | FastAPI, PostgreSQL, Docker |
| Workers | Python with VoxCPM2, on Windows, Mac or Linux |

## Problems and fixes

| Problem | Fix |
| --- | --- |
| A worker can lose power or internet in the middle of a job | It only borrows the job for a short time and has to keep renewing it. If it stops, the job goes to another worker, and a late second copy is refused |
| Two parts of the server locked the same rows in a different order and got stuck waiting for each other | Both now lock them in the same order |
| A failed job could charge someone for nothing | Credits are held when the job starts and given back once if it fails or is cancelled |
| Very short texts often came out wrong. In my test, single words failed 7 times out of 48 | I raised the shortest length the model is allowed to make. After that it was 1 out of 48 |

## Further improvements

- Release the Android app
- Calmer pacing on the voices that still read too fast

## Credits

The speech model is [VoxCPM2](https://github.com/OpenBMB/VoxCPM) by OpenBMB, under the Apache 2.0 licence. LynxTTS is the product I built around it. A friend helps with marketing and videos.

The code is private because it runs the live service.
