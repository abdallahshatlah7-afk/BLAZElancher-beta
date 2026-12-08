# Build an installable BLAZE test APK

This project includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.

1. Create a GitHub repository and upload the contents of this project ZIP.
2. Open the repository's **Actions** tab.
3. Select **Build BLAZE APK**.
4. Press **Run workflow** (or push to the `main` branch).
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, find **Artifacts**, and download `BLAZE-debug-APK`.
7. Extract the downloaded artifact. The file is `app-debug.apk`.
8. Transfer it to your Android device and install it. Android may ask you to allow installation from the app you used to open the APK.

Important:
- This produces a debug/test APK, not a finished launcher.
- Java and Rust buttons are placeholders in this early prototype.
- Bedrock button opens the Telegram group link supplied by the user.
- Do not install APKs from untrusted sources. Android's installation confirmation remains required.
