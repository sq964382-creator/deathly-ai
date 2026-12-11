# Deathly AI Assistant — Demo

## Acode में चलाने का तरीका
1. ZIP extract करो।
2. Acode में `Deathly_AI_Assistant` folder खोलो।
3. `index.html` खोलकर Preview/Run करो।
4. Microphone इस्तेमाल करने के लिए ब्राउज़र में अनुमति दो। बेहतर सपोर्ट के लिए Chrome और HTTPS/localhost preview इस्तेमाल करो।
5. चाहो तो Chrome के menu से “Add to Home screen” चुनो।

## अभी क्या काम करता है
- Anime-inspired 2D CSS avatar और हल्का animation
- हिंदी/मराठी/English के लिए भाषा चयन
- Browser speech synthesis (उपलब्ध आवाज़ों पर निर्भर)
- Browser speech recognition (समर्थित ब्राउज़र पर निर्भर)
- कुछ basic local replies, समय और तारीख
- News खोलने का shortcut
- ऐप खुली रहने पर सुबह 8 बजे reminder

## जरूरी सीमाएँ
- यह पूर्ण LLM/ऑनलाइन AI नहीं है; हर सवाल का जवाब नहीं दे सकता।
- 8 बजे reminder और mic तभी काम करेंगे जब पेज/ऐप चल रही हो। Android background execution के लिए native Android app, foreground service और OS permissions चाहिए।
- यह फोन की दूसरी apps, calls, messages, settings या screen को नियंत्रित नहीं करता।
- हमेशा-on-top avatar/overlay के लिए Android native app और विशेष permission चाहिए।
- Browser speech recognition कुछ ब्राउज़र/सेटअप में ऑडियो को ब्राउज़र/सेवा तक भेज सकती है। बहुत निजी जानकारी न बोलें।
- इस डेमो में चैट server पर नहीं भेजी जाती और reload पर محفوظ नहीं रहती।
- कोई ऐप 100% privacy की गारंटी नहीं दे सकती। Permissions और network behavior हमेशा जाँचें।

## सुरक्षा
Deathly जानबूझकर स्वतः फोन का नियंत्रण नहीं लेती। हर वास्तविक फोन-एक्शन के लिए स्पष्ट user confirmation आवश्यक होना चाहिए।
