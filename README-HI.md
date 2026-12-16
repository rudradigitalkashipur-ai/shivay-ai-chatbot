# Shivay AI V3 — Android + Vercel setup

## इस पैकेज में
- `index.html`: मोबाइल-फ्रेंडली chat dashboard, services, lead capture
- `api/chat.js`: server-side Gemini API proxy (API key browser में नहीं जाती)
- `package.json`, `vercel.json`

## Android मोबाइल से GitHub पर लगाएँ
1. GitHub में अपना Shivay AI project repository खोलें।
2. **Add file → Upload files** चुनें।
3. ZIP को पहले फोन में extract करें; अंदर की files/folders upload करें। `api` नाम का folder और उसके अंदर `chat.js` जरूर होना चाहिए।
4. `index.html`, `package.json`, `vercel.json` भी repository के root में हों।
5. Commit changes दबाएँ।

## Vercel में secret जोड़ें
1. Vercel Dashboard → अपना project → Settings → Environment Variables।
2. Name: `GEMINI_API_KEY`
3. Value: अपनी Gemini API key (इसे किसी chat, HTML या GitHub में paste न करें)।
4. Production, Preview, Development में जरूरत के अनुसार enable करें; Save।
5. Deployments → सबसे ऊपर latest deployment → Redeploy करें।

## जाँच
1. वेबसाइट खोलें और “नमस्ते” भेजें।
2. जवाब Gemini से आना चाहिए।
3. यदि “GEMINI_API_KEY सेट नहीं है” दिखे तो Environment Variable का नाम/सेटिंग जाँचकर Redeploy करें।
4. यदि quota या billing error आए तो Google AI Studio / Google Cloud में अपने key/project की quota और billing स्थिति जाँचें।

## जरूरी सुरक्षा/सीमाएँ
- API key केवल Vercel Environment Variable में रखें। `index.html` या `script.js` में कभी न रखें।
- अभी यह V3 starter single-owner demo है; इसमें login, tenant isolation, persistent database, admin analytics, paid subscriptions, payment gateway, rate limiting और production-grade abuse protection शामिल नहीं हैं। इसे पूर्ण multi-customer SaaS कहने से पहले ये modules जोड़ने होंगे।
- WhatsApp lead button में demo नंबर `917259638078` है। अपना सही business WhatsApp नंबर होने पर `index.html` में `wa.me` URL बदलें।
- AI की pricing/guarantees prompt में नहीं हैं; वास्तविक price list और policies जोड़ने से पहले सत्यापित करें।
