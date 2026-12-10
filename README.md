# Household tab

A small shared app for two people: bills (due dates, repeating bills, adjustable splits,
a running balance of who owes who, payment history), a grocery list and notes.

- The pages in this repository are served by GitHub Pages.
- The data lives in a Firebase project (Firestore), reached through anonymous sign-in.
- A household is joined with a 20-character access code; `firestore.rules` holds the
  database rules that enforce this.

To use it: open the site, choose "Start a new household", then send the invite link from
the "Household" button to your partner. On Android, use Chrome's menu > "Add to Home screen".
