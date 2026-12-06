# MAKSA ARAB — Store release readiness

This repository is being prepared for store distribution without replacing the existing web application or removing its features.

## Android build workflows

- `.github/workflows/android-apk.yml` creates a **debug APK for testing only**. It is not a Play Store release.
- `.github/workflows/android-play-release.yml` creates a release Android App Bundle (AAB), sets Android target API 36, and signs the bundle.
- The production workflow is manual: GitHub → Actions → “MAKSA ARAB - Android Play Store AAB” → Run workflow.

## Required GitHub Actions secrets

Before running the production workflow, add these repository secrets under Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Base64-encoded upload/release keystore file |
| `ANDROID_KEY_ALIAS` | Alias of the key in that keystore |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_PASSWORD` | Key password |

Keep the keystore and passwords private. Never commit them to this repository or paste them into source files. Back up the keystore securely; losing the upload key can complicate future updates.

The workflow intentionally stops if any signing secret is missing. A successful build artifact must be downloaded and checked before any store upload.

## Remaining release gates — do not skip

- Confirm the final app name, package ID (`com.maksa.arab.app`), icon, screenshots, and store descriptions.
- Review all Supabase tables, Row Level Security policies, storage policies, admin authorization, and exposed client configuration. A Supabase anon/publishable key may be present in a client app only when database/storage policies are correctly restrictive; service-role keys must never be shipped in the app.
- Verify every form, listing, supplier, media upload, admin action, and AI feature against the production backend.
- Publish a working privacy policy URL and complete Google Play Data safety disclosures based on actual SDKs and data flows.
- Confirm whether users can create accounts. If so, provide the required in-app and web account-deletion paths and test them end to end.
- Complete Google Play content rating, app access instructions, ads declaration (if applicable), target audience, and store listing.
- Verify versionCode/versionName strategy and Play App Signing configuration before the first production upload.
- For Apple App Store distribution, create a signed iOS archive and upload through App Store Connect. The existing simulator workflow is not an App Store deliverable.

## Important

No signing credentials are stored in this repository. No store submission is performed automatically. Passing CI is not proof of policy compliance, backend security, or store approval.
