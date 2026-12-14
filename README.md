# Attendance & Pay

Staff attendance and pay app. Each company gets its **own copy**: its own folder here (its own link) and its own Firebase project (its own data).

| Company | App link | Firebase project | Admin |
|---|---|---|---|
| Leon Electricians | https://kainatnaseer-khan.github.io/attendance-app/leon-electricians/ | `leon-attendance` | kainatnaseerkhan93@gmail.com |
| Prestige Admins | https://kainatnaseer-khan.github.io/attendance-app/prestige-admins/ | `prestige-attendance` | kainat@prestigeadmins.co.uk |

## Leon Timesheets & Pay
Link: https://kainatnaseer-khan.github.io/attendance-app/leon-timesheets/

Monthly timesheet and claim (days worked, contractor, site, fuel, materials), in the same Firebase project as the Leon attendance app, so employees and their passwords are shared.

- **Employees** fill in the month, tap the days they worked (full or half), save a draft or submit the claim, and print it as a PDF. They see a list of all their payments.
- **Accounts** (`accounts@leonelectricians.com`) sees every claim by month and clicks **Mark as paid** (amount, date, reference, optional note). The employee then sees: *"Thank you, [name]. We appreciate your work. We have paid you for the month of [month]."* next time they sign in. Accounts can also open a ready-made email with the same message.
- **Payment records** tab: every month paid to everyone, filter by employee or year, totals by employee, whether the employee has seen the thank-you, and CSV export.
- Try it without Firebase: add `?demo` to the link (accounts@demo.com / admin123, sara@demo.com / demo123).

### One-time setup in the Firebase console (project `leon-attendance`)
1. **Firestore Database → Rules**: paste the latest `firestore.rules` from this repo and **Publish** (it adds the `timesheets` rules and keeps the attendance rules).
2. **Firestore → Data → `admins`** → **Add document** → Document ID `accounts@leonelectricians.com` → field `role` = `admin`.
3. On the sign-in page, under **First time here? Set up your account**, enter `accounts@leonelectricians.com` and click **Email me a link**. Open the email, choose a password, then sign in. Employees can set up their account the same way.

Note: everyone in `admins` (including the attendance admin) can mark claims as paid.

## What's in here
- `template.html`: the blank app. Open it as it is and it runs in demo mode.
- `firestore.rules`: the security rules every company's Firebase project uses.
- `<company>/index.html`: each company's copy, connected to its own Firebase project.

## Adding a new company
1. In the [Firebase console](https://console.firebase.google.com), create a project (e.g. `acme-attendance`). Analytics and Gemini can be switched off.
2. **Authentication → Sign-in method → Email/Password → Enable.**
3. **Firestore Database → Create database** (location `europe-west2` London, production mode), then paste `firestore.rules` into the **Rules** tab and **Publish**.
4. **Firestore → Data → Start collection** `admins` → Document ID = the admin's email in lowercase → any field (e.g. `role` = `admin`).
5. **Authentication → Users → Add user** with the admin's email, or use "send a password link" on the app's sign-in page once step 6 is done.
6. **Project settings → Your apps → Web** → register → copy `apiKey`, `authDomain`, `projectId`, `appId`.
7. Copy `template.html` to `<company-name>/index.html`, paste those values into `FIREBASE_CONFIG` at the top, and set `COMPANY_NAME`.
8. **Authentication → Settings → Authorized domains → Add** `kainatnaseer-khan.github.io`.

## Updating the app
Changes to `template.html` aren't copied automatically. To update a company, copy the new template into its folder again and re-paste its `FIREBASE_CONFIG` block.
