WORDWISE Android project

Features:
- Large scrollable English word list with search and A-Z filters.
- Online dictionary lookup for definitions.
- Favorites and learned-word tracking saved on the device.
- Bottom navigation: Dictionary and Work & Money.
- Work & Money includes practical vocabulary (part-time job, full-time job, salary, wage, overtime, resume, job interview, freelancer, employer, employee, business, profit, budget, income, expense, savings, contract, promotion, customer, skills), each with a professional definition, a simple explanation, and five examples.

BUILD APK:
A prebuilt APK is not included. This source project can build one using Android Studio on a computer, or GitHub Actions in the cloud.

Cloud build using GitHub (can be done from a phone browser, but requires a GitHub account):
1. Create a new GitHub repository.
2. Upload the contents of this project folder to the repository (keep the .github/workflows/build-apk.yml file).
3. Open the repository's Actions tab and run "Build WORDWISE APK" (or push to main).
4. When the workflow finishes, open its run and download the "WORDWISE-debug-apk" artifact.
5. Extract the downloaded artifact ZIP; it contains app-debug.apk. Install it on your Android device.

The workflow uses Gradle and Android SDK on GitHub's build machine. The app's regular dictionary definitions are fetched online; the built-in word list and Work & Money entries are included locally.
