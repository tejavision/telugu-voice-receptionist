# Telugu AI Voice Receptionist (browser demo)

A single-file, phone-first web page that works like a shop receptionist you can talk to.
You speak Telugu or English into the mic, Gemini answers, and the page speaks the answer back.

- **Listening:** browser `webkitSpeechRecognition` (`te-IN`, switches to `en-IN` when you speak English). Free, no API cost.
- **Talking:** browser `speechSynthesis` with a Telugu voice when the device has one. Free, no API cost.
- **Thinking:** Gemini `gemini-3.5-flash-lite` via the Generative Language API. Needs your own API key.
- **Knowledge:** only what you paste into the Settings box (hours, menu, prices, location, delivery, stock).

## Use it

1. Open the page (Chrome on Android or Chrome/Edge on desktop).
2. Tap **Settings**, paste your Gemini API key, tap **Save key**. The key is stored in this browser's
   `localStorage` only. It is never in this repo, never in the page source, and is only sent to
   `generativelanguage.googleapis.com`.
3. Paste your shop details (hours, prices, delivery, stock) and tap **Save shop details**.
4. Tap the mic and speak, or type a question.

## Honest limits

- Chrome and Edge support speech recognition. Firefox does not. Safari on iOS supports it only partially.
- Telugu recognition (`te-IN`) needs internet and Google's speech service. If it fails, the page says so
  and the text box still works.
- Telugu *speaking* needs a Telugu TTS voice on the device. Android: Settings → System → Languages →
  Text-to-speech → install Telugu. Without it the page uses a fallback voice and the Telugu sounds wrong.
- The API key sits in the browser, so anyone using that browser profile can read it. Use a key with
  limits, and click **Forget key** on a shared device.

Sample shop data in the page is made up (M.M.Sri Bakery) - replace it with real details.
