# Nilenadi Cultura ERP

The company ERP as a website (GitHub Pages). Records are stored in the `nilenadi-erp` Firebase project
(Cloud Firestore, Mumbai) and logins use Firebase Authentication. The web config in `index.html` is a public
identifier; access is enforced by `firestore.rules` (role per user in `config/roles`).

No business data is stored in this repository.
