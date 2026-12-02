<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy — Meetora</title>
  <style>
    :root {
      --bg: #fdfaf7;
      --surface: #ffffff;
      --text: #221b1d;
      --muted: #615458;
      --primary: #8b1e3f;
      --accent: #f4e6ea;
      --border: #eadcdf;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px 64px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }
    .container {
      max-width: 820px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 36px 28px;
      box-shadow: 0 8px 30px rgba(34, 27, 29, 0.05);
    }
    .badge {
      display: inline-block;
      padding: 5px 12px;
      border-radius: 999px;
      background: var(--accent);
      color: var(--primary);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }
    h1 {
      margin: 12px 0 8px;
      font-size: 2rem;
      line-height: 1.2;
      color: var(--text);
    }
    .meta {
      color: var(--muted);
      font-size: 0.94rem;
      padding-bottom: 20px;
      margin-bottom: 28px;
      border-bottom: 1px solid var(--border);
    }
    h2 {
      margin-top: 28px;
      margin-bottom: 10px;
      font-size: 1.25rem;
      color: var(--primary);
    }
    h3 {
      margin-top: 18px;
      margin-bottom: 6px;
      font-size: 1.04rem;
      color: var(--text);
    }
    ul {
      padding-left: 20px;
      margin: 8px 0 14px;
    }
    li { margin-bottom: 6px; }
    .callout {
      background: var(--accent);
      border-left: 4px solid var(--primary);
      padding: 12px 16px;
      border-radius: 8px;
      margin: 14px 0;
      font-size: 0.95rem;
    }
    code {
      background: #f5eff1;
      padding: 2px 6px;
      border-radius: 6px;
      font-size: 0.9em;
    }
    a { color: var(--primary); }
    footer {
      margin-top: 36px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <main class="container">
    <span class="badge">Meetora Matrimony</span>
    <h1>Privacy Policy</h1>
    <div class="meta">
      <strong>Effective Date:</strong> December 2, 2026 &middot;
      <strong>Last Updated:</strong> December 2, 2026<br />
      <strong>App Package:</strong> <code>com.aistudio.meetora.m7q4kp</code> &middot;
      <strong>Developer:</strong> <code>Gaurav Kumar</code><br/>
      <strong>Contact Email:</strong> <code>alexhardenberg59@gmail.com</code>
    </div>

    <h2>1. Overview</h2>
    <p>
      Meetora ("we", "our", or "us") operates the <strong>Meetora</strong> mobile application, a matrimony and
      relationship discovery platform designed for verified adults seeking marriage and lifelong partnership.
      This Privacy Policy explains what personal data we collect, how it is used and protected, and the rights
      you have regarding your information.
    </p>

    <h2>2. Eligibility (18+ Adults Only)</h2>
    <p>
      Meetora is strictly intended for adults aged <strong>18 years or older</strong> (profiles are bounded between
      ages 18 and 85). We do not knowingly collect personal information from anyone under 18. If you believe a
      minor has created an account, contact us at <code>[YOUR_SUPPORT_EMAIL]</code> for immediate removal.
    </p>

    <h2>3. Information We Collect</h2>
    <h3>A. Account &amp; Authentication Data</h3>
    <p>When you register or sign in using <strong>Google Sign-In</strong> (via Android Credential Manager and Firebase Authentication), we collect:</p>
    <ul>
      <li>Your unique Firebase user ID (<code>uid</code>)</li>
      <li>Display name, email address, and email verification status</li>
    </ul>
    <p>
      <em>If you also enable Phone Number/OTP or Email &amp; Password sign-in in your Firebase project, Firebase Authentication processes those phone or email credentials directly.</em>
    </p>

    <h3>B. Matrimony Profile &amp; Biodata (Discoverable to Authenticated Members)</h3>
    <ul>
      <li><strong>Identity &amp; Location:</strong> Full name, age, gender, partner preference, city, and country</li>
      <li><strong>Career &amp; Bio:</strong> Profession, education, short biography, and optional profile photo URL/URI</li>
      <li><strong>Cultural &amp; Lifestyle Details:</strong> Religion/culture, mother tongue, marital status, family values, diet, smoking/drinking habits, marriage timeline, core values, and hobbies</li>
      <li><strong>Trust Signals:</strong> Verification tier (Basic, Verified+, Guardian Gold), trust score, and completion status</li>
    </ul>
    <div class="callout">
      <strong>Visibility Control:</strong> Only profiles marked complete are discoverable to other <strong>signed-in</strong> Meetora users. Unauthenticated visitors cannot browse member profiles.
    </div>

    <h3>C. Private Security &amp; Verification Vault (Strictly Owner-Only)</h3>
    <ul>
      <li>Contact email address and optional phone number</li>
      <li>Government ID type and <strong>only the last 4 digits</strong> of the ID reference (full government ID numbers and document scans are not collected or stored)</li>
      <li>Verification status indicators (ID check, selfie check, and safety charter pledge)</li>
      <li>Optional family/guardian reference name and relationship</li>
      <li>Privacy toggles (hiding last name on discovery cards and requiring verified-only matches)</li>
    </ul>

    <h3>D. Partner Preferences &amp; Private Shortlist (Strictly Owner-Only)</h3>
    <ul>
      <li>Age range, preferred cities, timeline, family values, diet preference, and verified-only filters</li>
      <li>Custom compatibility algorithm weights (Values, Lifestyle, Intent, Background, and Trust)</li>
      <li>Private shortlist bookmarks and personal notes</li>
    </ul>

    <h3>E. Interests &amp; Private Match Messaging</h3>
    <ul>
      <li><strong>Interests:</strong> Sender and recipient metadata, compatibility score, introductory message, and status (<code>pending</code>, <code>accepted</code>, <code>declined</code>, <code>withdrawn</code>), restricted strictly to the two participants.</li>
      <li><strong>Match Chat:</strong> Unlocked only after mutual acceptance and accessible exclusively to the matched pair.</li>
    </ul>

    <h3>F. Device Permissions &amp; Photo Selection</h3>
    <ul>
      <li>Uses <code>INTERNET</code> and <code>ACCESS_NETWORK_STATE</code> solely for secure cloud connectivity.</li>
      <li>Uses the zero-permission <strong>Android Photo Picker</strong> (<code>PickVisualMedia</code>) for profile photo selection—no broad storage permissions are requested.</li>
      <li>Does not access background GPS location, device contacts, microphone, or third-party ad networks.</li>
    </ul>

    <h2>4. How We Use Your Information</h2>
    <ul>
      <li>Authenticate accounts and protect session integrity.</li>
      <li>Compute transparent compatibility scores and rank discoverable profiles.</li>
      <li>Display verification badges and trust scores to promote safe, authentic matchmaking.</li>
      <li>Deliver matrimonial interest requests and private messaging between matched members.</li>
    </ul>
    <p><strong>We never sell your personal data or show third-party behavioral ads.</strong></p>

    <h2>5. Third-Party Services &amp; Sharing</h2>
    <p>
      Meetora uses <strong>Google Firebase</strong> (Firebase Authentication and Google Cloud Firestore) to securely
      authenticate users and store application data under Google's security infrastructure. See
      <a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">Google's Privacy Policy</a>
      and <a href="https://firebase.google.com/support/privacy" target="_blank" rel="noopener noreferrer">Firebase Privacy &amp; Security</a>.
    </p>
    <p>
      Your Private Security Vault, Matching Preferences, and Private Shortlist are isolated by server-side security rules
      and are never visible to other members.
    </p>

    <h2>6. Data Security</h2>
    <ul>
      <li><strong>Encryption:</strong> Data is encrypted in transit (HTTPS/TLS) and at rest by Google Cloud Firestore.</li>
      <li><strong>Zero-Trust Security Rules:</strong> Server-side rules enforce strict authentication, owner-only write checks, field validation, and participant-only access for interests and chat.</li>
    </ul>

    <h2>7. Retention &amp; Account Deletion</h2>
    <p>
      Data is retained while your account remains active. You can update your profile, privacy preferences, or shortlist
      inside the app at any time. To request permanent deletion of your account and all associated Firestore records,
      email <code>[YOUR_SUPPORT_EMAIL]</code> from your registered email address with the subject
      <strong>"Meetora Account Deletion Request"</strong>. Verified requests are processed within 30 days.
    </p>

    <h2>8. Your Privacy Rights</h2>
    <p>
      Depending on your region, you may have rights to access, correct, export, or delete your personal data, or withdraw
      consent. Contact <code>[YOUR_SUPPORT_EMAIL]</code> to submit any privacy request.
    </p>

    <h2>9. Changes to This Policy</h2>
    <p>
      We may update this Privacy Policy periodically. Any updates will appear on this page with an updated
      "Last Updated" date.
    </p>

    <footer>
      <strong>Contact:</strong> <code>Gaurav Kumar</code> &middot;
      <code>alexhardenberg59@gmail.com</code> &middot;
      <code>Phone number: +919068163859</code>
    </footer>
  </main>
</body>
</html>
