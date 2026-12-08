# Test Case: Navigation to Practo Assured (`Home -> For Providers -> Practo Assured`)

## Test Case Summary

| Field | Details |
| :--- | :--- |
| **Test Case ID** | `TC_01` |
| **Title** | Verify navigation to Practo Assured from Home page via For Providers menu |
| **Module / Flow** | `Home -> For Providers -> Practo Assured` |
| **Priority** | High |
| **Severity** | Critical |
| **Test Status** | **Fail** |
| **Target URL** | `assured.practo.com` |
| **Evidence** | [TC_01.mp4](./TC_01.mp4) |

---

## Preconditions

1. User has an active internet connection and a web browser open.
2. User is on the Practo Home page (`www.practo.com`).

---

## Test Steps

| Step # | Action | Expected Result | Actual Result |
| :---: | :--- | :--- | :--- |
| 1 | Open the Practo Home page (`www.practo.com`). | Practo Home page loads with the top navigation bar visible (`Find Doctors`, `Video Consult`, `Lab Tests`, `Surgeries`, `For Corporates`, `For Providers`, `Security & help`, `Login / Signup`). | Practo Home page loads as expected. |
| 2 | Click on **For Providers** in the top navigation bar. | The **For Providers** dropdown menu opens displaying: `Practo Assured` (with `NEW` badge), `Practo Prime`, `Software for providers`, `List your practice for free`, and `ABDM`. | Dropdown menu opens with all expected options visible. |
| 3 | Click on **Practo Assured** from the dropdown menu. | The user is redirected to a working, live Practo Assured page hosted by Practo. | A new browser tab opens at `assured.practo.com` showing a Wix error page (`Reconnect Your Domain \| Wix...`) with the message: *"This domain isn't connected to a site"*. |

---

## Expected Result

Clicking **Practo Assured** under **For Providers** should open an active, valid Practo Assured landing page with relevant provider information and Practo branding.

---

## Actual Result (Defect Observed)

Clicking **Practo Assured** opens a new tab at `assured.practo.com`, which fails to load any Practo content and instead displays a default Wix domain disconnection error page:

- **Tab Title:** `Reconnect Your Domain | Wix...`
- **Page Heading:** `This domain isn't connected to a site`
- **Subtext:** `If this domain is yours, head to the Domains page in your Wix Dashboard.` / `Dreaming of your own domain? Claim one now on Wix.`
- **CTA Displayed:** `Get a Domain`



https://github.com/user-attachments/assets/04035479-eefb-42db-8867-3c549afff1ad



---

## Defect Details

- **Summary:** `For Providers -> Practo Assured` link redirects to an unconfigured/disconnected Wix domain (`assured.practo.com`).
- **Impact:** Providers and users clicking **Practo Assured** from the main navigation bar encounter a broken external placeholder page instead of the Practo Assured service page.
- **Recommended Action:** Reconnect `assured.practo.com` to the intended Practo Assured site/DNS configuration, or update the **Practo Assured** link target in the **For Providers** dropdown menu.
