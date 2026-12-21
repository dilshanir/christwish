# ChristWish – go live in 5 minutes

1. https://console.firebase.google.com → Add project → Build → **Firestore Database** → Create (production mode).
2. Project settings → Your apps → Web (`</>`) → copy `apiKey` and `projectId` into `CFG` at the top of the `<script>` in `index.html`.
3. Firestore → **Rules** → paste and publish (this locks gifts on the SERVER until Christmas, not just in the browser):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /trees/{id}  { allow get: if true;
                         allow create: if request.resource.data.name is string && request.resource.data.name.size() <= 40; }
    match /wishes/{id} { allow create: if request.resource.data.msg is string && request.resource.data.msg.size() <= 500;
                         // earliest Dec 25 anywhere on Earth (UTC+14) = Dec 24 10:00 UTC
                         allow read: if request.time >= timestamp.date(2026, 12, 24) + duration.value(10, 'h'); }
    match /stats/{id}  { allow create: if request.resource.data.kind in ['visit','tree','wish','candle','pledge'];
                         allow read: if true; }
  }
}
```
4. Google Cloud Console → APIs & Services → Credentials → restrict the API key to your website's domain.
5. Deploy `index.html` (Vercel / Netlify / GitHub Pages — any static host).

Test before Christmas: with no Firebase keys the site runs in demo mode (data in your browser only) and `index.html#/t/CODE?preview` opens the tree early.
Next year: change `2026` in `OPEN_AT` and in the rules.
