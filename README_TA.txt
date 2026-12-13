CAPTAIN AI — Prototype 0.3

முக்கியம்:
- இது Android APK அல்ல; Android Chrome-ல் HTTPS website ஆக host செய்த பிறகு "Add to Home screen" மூலம் app போல நிறுவலாம்.
- AI chat இயங்க OpenAI API key அவசியம். ChatGPT subscription-இல் இருந்து API usage தனியாக இருக்கலாம்.
- API key-ஐ index.html-ல் எழுத வேண்டாம். .env கோப்பில் மட்டும் வைக்கவும்.
- மொபைல்/கணினியில் Node.js 20+ தேவை.

இயக்குவது:
1. இந்த ZIP-ஐ கணினியில் Extract செய்யவும்.
2. Node.js 20+ நிறுவவும்.
3. இந்த project folder-ல் terminal திறந்து: npm install
4. .env.example-ஐ .env என்று நகலெடுக்கவும்.
5. .env-ல் OPENAI_API_KEY=... என்ற இடத்தில் உங்கள் API key இடவும்.
6. npm start
7. உலாவியில் http://localhost:3000 திறக்கவும்.

Android-ல் நிறுவ:
1. முதலில் இந்த project-ஐ HTTPS hosting-ல் வெளியிட வேண்டும்.
2. Android Chrome-ல் அந்த HTTPS முகவரியைத் திறக்கவும்.
3. Chrome menu (⋮) > Add to Home screen / Install app.

இந்த ZIP-ஐ மட்டும் திறந்தால் AI சேவை தானாக இயங்காது. Hosting, API key, Node server தேவை.
