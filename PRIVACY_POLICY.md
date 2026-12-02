# Privacy Policy of Meetora
Effective Date: December 2, 2026 , 
Last Updated: December 2, 2026 , 
Application Name: Meetora (com.aistudio.meetora.m7q4kp) , 
Developer / Data Controller: Gaurav Kumar,
Contact Email: alexhardenberg59@gmail.com
1. Overview
Meetora ("we", "our", or "us") operates the Meetora mobile application, a matrimony and relationship discovery platform designed for verified adults seeking marriage and lifelong partnership.
This Privacy Policy explains what personal information we collect, how we use and protect it, when it is visible to other members, and the choices you have regarding your information. By creating an account or using Meetora, you agree to the practices described in this Privacy Policy.
2. Eligibility (18+ Adults Only)
Meetora is strictly intended for adults aged 18 years or older (profiles are bounded between ages 18 and 85). We do not knowingly collect personal information from anyone under 18. If you believe a minor has provided personal information to Meetora, please contact us at alexhardenberg59@gmail.com so we can promptly remove the account and associated data.
3. Information We Collect
A. Account & Authentication Data
When you register or sign in using Google Sign-In (via Android Credential Manager and Firebase Authentication), we receive:
Your unique Firebase user identifier (uid)
Your Google account display name
Your email address and email verification status
(If you enable additional sign-in methods such as Phone Number/OTP or Email & Password in your Firebase project, Firebase Authentication will also process the corresponding phone number or email credentials you submit.)
B. Matrimony Profile & Biodata (Discoverable to Authenticated Members)
When you complete your profile during onboarding or inside the Verify & Profile tab, we store the following information in Cloud Firestore:
Basic Identity & Location: Full name, age, gender, partner preference (lookingFor), city, and country
Career & Bio: Profession, education, short biography, and optional profile photo URL/URI
Cultural & Lifestyle Preferences: Religion or culture, mother tongue, marital status, family values, diet, smoking and drinking habits, marriage timeline, core values, and hobbies
Trust Metadata: Computed verification tier (e.g., Basic, Verified+, Guardian Gold), trust score, and profile completion status
Visibility Note: Profiles marked complete are discoverable only to other signed-in Meetora users. Incomplete drafts are excluded from public discovery queries.
C. Private Security & Verification Vault (Strictly Owner-Only)
To support trust verification and safety controls without exposing sensitive records on discovery cards, Meetora stores a separate private security document accessible only by you:
Contact email address and optional phone number
Government ID type and only the last 4 digits of the ID reference (full government ID numbers and raw ID document files are not required or stored by default)
Verification status indicators (ID verification check, selfie check, and safety charter pledge acceptance)
Optional family/guardian reference name and relationship
Privacy settings (e.g., hiding last name on discovery views and requiring verified-only matches)
D. Partner Preferences & Private Shortlist (Strictly Owner-Only)
We store your custom compatibility criteria and bookmarks privately under your user account:
Preferred age range, preferred cities, timeline, family values, diet preference, and verified-only filter
Custom compatibility algorithm weights across Values, Lifestyle, Intent, Background, and Trust Score
Private shortlist bookmarks and personal notes about shortlisted profiles
E. Interests & Private Match Conversations
When you interact with other members:
Matrimonial Interests: Sender/receiver IDs, display names, cities, verification tier, compatibility score, introductory message, and status (pending, accepted, declined, withdrawn). Access is restricted strictly to the sender and recipient.
Match Rooms & Chat Messages: Created only when an interest is accepted. Messages are readable and writable solely by the two matched participants.
F. Device Permissions & Photo Selection
Meetora follows a least-privilege permission model:
INTERNET and ACCESS_NETWORK_STATE permissions are used solely to communicate securely with Firebase Authentication and Cloud Firestore.
Profile photo selection uses the zero-permission Android Photo Picker (PickVisualMedia), so Meetora never requests broad storage or media library permissions (READ_MEDIA_IMAGES / READ_EXTERNAL_STORAGE).
Meetora does not request background location tracking, contacts access, microphone, or third-party advertising IDs.
4. How We Use Your Information
We use your data strictly to provide and secure Meetora's core matrimony features:
Authentication & Account Security: Verify your identity and isolate user sessions.
Compatibility Scoring & Match Discovery: Compute transparent, user-weighted compatibility breakdowns and rank discoverable profiles.
Trust & Safety Verification: Calculate verification tiers and trust scores and enforce community safety charter pledges.
Connections & Messaging: Deliver matrimonial interest requests and enable private chat once both members accept.
Service Reliability: Troubleshoot errors and enforce server-side data validation rules.
We do not sell your personal data, rent your biodata to third parties, or display third-party behavioral advertising inside the app.
5. Third-Party Services & Data Sharing
Meetora relies on Google Firebase infrastructure (operated by Google LLC) to provide backend services:
Firebase Authentication (identity verification and session tokens)
Google Cloud Firestore (cloud database storage and server-side security rule enforcement)
Google processes this data in accordance with the Google Privacy Policy and Firebase Privacy and Security documentation.
Information is shared with other authenticated Meetora users only as follows:
Your public matrimony profile fields when your profile is marked complete.
Your introductory message and basic profile summary when you send a matrimonial interest.
Your private chat messages with a mutually accepted match.
Your Private Security Vault, Matching Preferences, and Private Shortlist are never shared with other users.
6. Data Security
We implement multiple layers of protection for your personal data:
Encryption in Transit & at Rest: All network communication with Firebase uses HTTPS/TLS encryption, and Cloud Firestore encrypts stored data at rest.
Zero-Trust Security Rules: Server-side Firestore Security Rules deny all unauthenticated access, enforce strict user ownership (request.auth.uid), validate field types and lengths on every write, and prevent cross-user tampering or spoofing.
Session Isolation: Signing out clears local Credential Manager state and terminates active Firestore listeners.
7. Data Retention & Account Deletion
We retain your profile, preferences, private security info, interests, and match conversations for as long as your account remains active so your data stays synced across sessions.
How to Manage or Delete Your Data
Edit or Update In-App: You can edit your profile fields, privacy toggles, verification details, preferences, or remove shortlist entries at any time inside the app.
Withdraw Interests: You may withdraw pending interests you sent at any time.
Request Full Account & Data Deletion: To request permanent deletion of your Firebase Authentication account, public profile, private security vault, shortlist, and associated records, please email alexhardenberg59@gmail.com from your registered email address with the subject line "Meetora Account Deletion Request". We will process verified deletion requests within 30 days (unless retention is required by law or active safety/abuse investigations).
8. Your Privacy Rights
Depending on your jurisdiction (such as India's Digital Personal Data Protection Act, the EU/UK GDPR, or US state privacy laws), you may have the right to:
Access a copy of the personal data we hold about you
Correct inaccurate or outdated profile details
Withdraw consent or request deletion of your personal data
Object to or restrict certain processing activities
To exercise any of these rights, contact us at alexhardenberg59@gmail.com
9. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect new features, legal requirements, or security improvements. Any updates will be posted at this URL with a revised "Last Updated" date. Continued use of Meetora after updates take effect constitutes acceptance of the revised policy.
10. Contact Us
If you have questions, safety concerns, or privacy requests regarding Meetora, contact:
Developer / Team: Gaurav Kumar,
Email: alexhardenberg59@gmail.com,
Phone number: +919068163859
