# Spark — getting it into the App Store and Play Store

This turns the Spark web app into a real native app you can submit to both stores.
Work top to bottom. Nothing here can be skipped.

---

## Before you start — what it costs and what you need

| | Apple App Store | Google Play Store |
|---|---|---|
| Account fee | **$99 / year** | **$25 once** |
| Computer needed | **A Mac** (required — Xcode is Mac only) | Any Mac, Windows or Linux |
| Software | Xcode (free, Mac App Store) | Android Studio (free) |
| Review time | 1–3 days typically, longer for dating apps | A few hours to 3 days |
| Sign up at | developer.apple.com/programs | play.google.com/console |

**Apple requires a Mac.** There is no way around this. If you don't have one, options are
a Mac mini (cheapest Apple hardware), a cloud Mac service like MacStadium, or building
via a CI service such as Codemagic or Ionic Appflow.

---

## Step 1 — Install the tools

Install [Node.js](https://nodejs.org) (LTS version), then in a terminal:

```bash
cd spark-app
npm install
```

## Step 2 — Set your app identity

Open `capacitor.config.json` and change `appId` from `com.yourcompany.spark` to your own
reverse-domain ID, for example `com.jsmith.spark`. **This can never be changed after your
first submission**, so pick carefully. It doesn't need to be a domain you own.

## Step 3 — Create the native projects

```bash
npx cap add ios
npx cap add android
npm run icons      # generates every icon and splash size from resources/icon.svg
npx cap sync
```

## Step 4 — Run it on a real phone

```bash
npm run android    # opens Android Studio → press Run
npm run ios        # opens Xcode → select your iPhone → press Run
```

For iOS, in Xcode: select the project → **Signing & Capabilities** → tick *Automatically
manage signing* → choose your Team. The camera will now work for Go Live.

---

## Step 5 — Things that MUST be true before you submit

Dating apps get extra scrutiny. These are the usual rejection reasons.

### Already built into the app ✅
- Age gate — 18+ enforced at sign-up
- Report a person, from their profile and from a live stream
- Block a person, with an unblock list
- Community guidelines published in-app
- **In-app account deletion** (Apple has required this since 2022)
- No card numbers collected anywhere

### You still have to do these ❌

**1. A real backend.** Right now accounts, matches and coins exist only in the phone's
memory and vanish when the app closes. Reviewers will spot this. You need real
sign-in and a database — **Firebase** is the fastest route (Authentication for real SMS
and email codes, Firestore for profiles and matches).

**2. Coins must use official in-app purchase.** This one catches people out and costs
money. Apple and Google both require that **digital goods** — coins, gifts, boosts — are
sold through *their* payment systems, taking roughly **15–30%**. Using Stripe or your own
card flow for coins gets the app **rejected**. Stripe is only allowed for physical goods.
Use `@capacitor-community/in-app-purchases` or RevenueCat, and replace the demo payment
sheet.

**3. Live streaming needs infrastructure and live moderation.** The camera works, but
strangers can't actually watch you — that needs a streaming service such as Agora,
LiveKit, Mux or 100ms. Both stores also require that live user content is **moderated**,
with a way to act on reports within 24 hours.

**4. A public privacy policy URL.** Both stores need a working link. The in-app text is a
template only — have a lawyer produce the real one. If you're in the UK or EU, GDPR
applies and location data plus dating preferences count as sensitive.

**5. Age rating.** Set 17+ on Apple, and Mature on Google. Declare dating, user-generated
content, and in-app purchases honestly. Getting this wrong is an instant rejection.

**6. Apple's copycat rule (guideline 4.3).** Apple rejects dating apps that look like
generic templates. Spark needs a genuine reason to exist — the live streaming angle is
a real differentiator, so lead with it in your description.

---

## Step 6 — Submit

### Google Play (do this one first — it's cheaper, faster and more forgiving)
1. In Android Studio: **Build → Generate Signed Bundle** → *Android App Bundle*
2. Create a keystore and **back it up somewhere safe** — lose it and you can never update your app again
3. In the Play Console: create the app, complete the Data Safety form, upload the `.aab`
4. Start with **internal testing** to check everything works, then promote to production

### Apple App Store
1. In Xcode: set the version and build number, then **Product → Archive**
2. **Distribute App → App Store Connect → Upload**
3. In App Store Connect: create the listing, add screenshots, set the 17+ age rating
4. Fill in **App Privacy** honestly, and add demo login details in *App Review Information*
   — reviewers must be able to sign in, so give them a test account that works
5. Submit for review

**Screenshots needed:** iPhone 6.7" and 6.5"; Android phone plus a 1024×500 feature graphic.
You can take these from the running app.

---

## Realistic timeline

| Stage | Time |
|---|---|
| Native build running on your phone | An afternoon |
| Firebase backend and real sign-in | 1–2 weeks |
| In-app purchases for coins | 1 week |
| Live streaming infrastructure | 2–4 weeks |
| Store review and fixing rejections | 1–3 weeks |

**Suggested order:** get it running on your own phone first, then Firebase, then ship to
Google Play as a test, then in-app purchases, then Apple, and add real live streaming last —
it's the most expensive piece to run.

A first rejection is normal. Apple tells you the guideline number; fix it and resubmit.
