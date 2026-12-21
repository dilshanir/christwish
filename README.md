# ChristWish – go live in 5 minutes

1. https://console.firebase.google.com → Add project → Build → **Firestore Database** → Create (production mode).
2. Project settings → Your apps → Web (`</>`) → copy `apiKey` and `projectId` into `CFG` at the top of the `<script>` in `index.html`.
3. Firestore → **Rules** → paste and publish (this locks gifts on the SERVER until Christmas, not just in the browser):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /trees/{c} {
      allow get: if true;
      allow create: if request.resource.data.keys().hasOnly(['name','t']) && request.resource.data.name is string && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 40 && existsAfter(/databases/$(db)/documents/secrets/$(c));
      match /wishes/{w} {
        allow create: if request.resource.data.keys().hasOnly(['name','msg','icon','t']) && request.resource.data.msg is string && request.resource.data.msg.size() > 0 && request.resource.data.msg.size() <= 500 && request.resource.data.name is string && request.resource.data.name.size() <= 40 && request.resource.data.icon is string && request.resource.data.icon.size() <= 2 && exists(/databases/$(db)/documents/trees/$(c));
        allow read: if request.auth != null && request.time >= timestamp.date(2026, 12, 24) + duration.value(10, 'h') && exists(/databases/$(db)/documents/claims/$(c + '_' + request.auth.uid));
      }
    }
    match /secrets/{c} {
      allow create: if request.resource.data.keys().hasOnly(['k']) && request.resource.data.k is string && request.resource.data.k.size() >= 16 && request.resource.data.k.size() <= 64 && !exists(/databases/$(db)/documents/trees/$(c)) && existsAfter(/databases/$(db)/documents/trees/$(c));
    }
    match /claims/{cid} {
      allow create: if request.auth != null && request.resource.data.keys().hasOnly(['code','proof']) && cid == request.resource.data.code + '_' + request.auth.uid && request.resource.data.proof == get(/databases/$(db)/documents/secrets/$(request.resource.data.code)).data.k;
    }
    match /stats/{id} {
      allow create: if request.resource.data.keys().hasOnly(['kind','code','t']) && request.resource.data.kind in ['visit','tree','wish','candle','pledge'] && request.resource.data.code is string && request.resource.data.code.size() <= 8;
      allow read: if true;
    }
  }
}
```

**Also required:** Firebase console → Authentication → Sign-in method → enable **Anonymous**.
Privacy model: the share link only lets friends hang gifts. Reading gifts needs the private key shown once when the tree is planted (stored in `secrets/`, which no client can read).
4. Google Cloud Console → APIs & Services → Credentials → restrict the API key to your website's domain.
5. Deploy `index.html` (Vercel / Netlify / GitHub Pages — any static host).

Test before Christmas: with no Firebase keys the site runs in demo mode (data in your browser only) and `index.html#/t/CODE?preview` opens the tree early.
Next year: change `2026` in `OPEN_AT` and in the rules.
