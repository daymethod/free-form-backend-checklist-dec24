# Free Form Backend Checklist — Dec 24

A free form endpoint is a dependency. Audit it before production enquiries depend on it:

1. Submissions cap math: monthly/per-form; spam and test entries may count.
2. Spam defence: honeypot, captcha, filtering and false positives.
3. File uploads: types, max size, storage and download access.
4. Notifications: email alerts, webhooks and sender auto-reply.
5. CSV/JSON export, retention days and delete-on-exit.
6. Custom thank-you redirect, AJAX/JSON response and CORS.
7. Privacy: where submissions are stored and who can read them.
8. Quota-end behaviour: pause, drop, bill or delete — test before launch.

Daily open-source checklists: https://t.me/day_method
