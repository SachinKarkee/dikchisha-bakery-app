HOW TO GET YOUR APK (no coding, free, ~10 minutes)

1. Create a free account at github.com and make a NEW repository (name: dikchisha-bakery-app).
2. Upload EVERYTHING inside this android-app folder (including the hidden .github folder)
   to that repository. Tip: GitHub "Add file > Upload files", drag the folder contents in.
   If the hidden .github folder won't upload, create the file manually:
   Add file > Create new file > name it  .github/workflows/build-apk.yml  and paste the contents.
3. Open the "Actions" tab > "Build Dikchisha Bakery APK" > "Run workflow".
4. After ~5 minutes click the finished run and download the artifact "dikchisha-bakery-apk" (a zip).
   Unzip it: inside is  dikchisha-bakery.apk
5. Upload dikchisha-bakery.apk to the ROOT of your AwardSpace site (same folder as index.html).
   The website's "Download App" button then downloads it automatically.

The app loads your live website, so any change you make to the site (menu, prices, orders)
shows up in the app instantly - you never need to rebuild the APK for content changes.
