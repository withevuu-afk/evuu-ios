# Evuu iOS — test build (sirf apne iPhone ke liye)

Ye PWABuilder ke iOS project ka GitHub package hai. Is repo ko GitHub par
upload karte hi "Actions" me Mac par app build hogi aur ek unsigned
`Evuu-unsigned.ipa` milegi, jise Sideloadly se apne Apple ID se sign karke
apne iPhone par test kiya ja sakta hai (7 din me expire hoti hai).

## Steps
1. Is folder ke andar ki saari files/folders GitHub ke naye PUBLIC repo me
   upload karo (repo ka naam: evuu-ios).
2. Upload hote hi Actions tab me build chalegi (10-15 minute lag sakte hain).
3. Build green ho jaye to usi run ke neeche "Artifacts" me `Evuu-IPA`
   download karo — usi me IPA file hai.
4. Windows par Sideloadly kholo, iPhone jodo, IPA drag karo, apna Apple ID
   dalo aur Start dabao.
5. iPhone par: Settings → General → VPN & Device Management → apni Apple ID
   wale profile ko Trust karo. Phir Evuu app khulega.
