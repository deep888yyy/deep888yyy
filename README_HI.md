# RUPAK AI FACE SWAP — Android Starter v1.0

यह Android Studio का शुरुआती प्रोजेक्ट है। इसमें ऐप का UI और Android photo/video picker काम करते हैं।
**यह अभी वास्तविक AI face-swap नहीं करता।** AI प्रोसेसिंग जोड़ने के लिए सुरक्षित backend और किसी face-swap API की जरूरत होगी।

## Android ऐप खोलना
1. ZIP को कंप्यूटर पर extract करें।
2. Android Studio में `RupakAIFaceSwap` फोल्डर खोलें।
3. Gradle Sync पूरा होने दें।
4. फोन में USB debugging चालू करके Run दबाएँ।
5. APK बनाने के लिए: Build > Build Bundle(s) / APK(s) > Build APK(s)

## अगला जरूरी चरण: AI सर्वर
ऐप से सीधे किसी provider की secret API key इस्तेमाल न करें। एक HTTPS backend बनाया जाएगा:
- Android app चुनी गई image/video को backend पर upload करेगा।
- Backend provider API को सुरक्षित तरीके से call करेगा।
- App task status check करेगा और तैयार MP4 डाउनलोड करेगा।

Magic Hour जैसे providers signup पर सीमित free credits देते हैं; उसके बाद वीडियो प्रोसेसिंग paid हो सकती है। Provider की वर्तमान pricing और API terms integration से पहले जाँचें।

## सुरक्षा और सहमति
केवल अपनी या स्पष्ट अनुमति प्राप्त व्यक्ति की likeness इस्तेमाल करें। बिना सहमति किसी की पहचान बदलकर भ्रामक वीडियो न बनाएँ। अपलोड की गई मीडिया को सुरक्षित रखें और काम पूरा होने पर हटाने की व्यवस्था रखें।

## अभी क्या काम करता है?
- Android app shell
- Photo picker
- Video picker
- Selection status
- Dark branded UI

## अभी क्या बाकी है?
- Backend hosting
- Face-swap API credentials
- Multipart upload + task polling
- Result preview/download
- Error handling, upload limits, deletion policy
