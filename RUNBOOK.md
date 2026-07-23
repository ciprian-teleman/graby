# RUNBOOK — colectarea lunară a facturilor

Pași pe care îi urmează sesiunea Claude declanșată de rutina lunară.
Luna țintă = luna calendaristică precedentă datei rulării.

## 1. Citește configurația

Citește `config.yaml` din acest repo (adresa contabilei, furnizori, mod trimitere).

## 2. Caută facturile în Gmail

Pentru luna țintă, rulează căutări Gmail:

- per furnizor: `from:<expeditor> after:<prima_zi> before:<prima_zi_luna_curentă>`
- generic: `{subject:invoice subject:receipt subject:factura} has:attachment` pe
  același interval, ca să prindă furnizori neconfigurați.

Pentru fiecare factură găsită, notează: furnizor, dată, sumă și monedă (din
corpul emailului), și dacă are PDF atașat sau doar link de descărcare
(Stripe/Paddle trimit de regulă link „Download invoice/receipt").

## 3. Compune draftul către contabilă

Creează un **draft** în Gmail (nu trimite direct decât dacă `trimitere.mod: direct`):

- Către: adresa din config. Subiect: `Facturi furnizori — <luna> <an>`
- Corp în română, ton simplu și prietenos: listă cu furnizor / sumă / dată,
  total per monedă, și linkurile de descărcare pentru facturile fără PDF atașat.
- Atașează PDF-urile unde e posibil. Dacă uneltele Gmail din sesiune nu pot
  atașa fișiere sau descărca atașamente, include în draft linkurile de download
  și menționează în raportul către utilizator care facturi trebuie atașate
  manual (cu link direct spre emailul-sursă).

## 4. Raportează utilizatorului

Mesaj scurt: câte facturi găsite, totalurile, ce furnizori nu au trimis nimic
luna asta (posibil billing-email nesetat — vezi tabelul din README), și linkul
către draft. Dacă nu s-a găsit nicio factură, spune explicit că probabil
facturile nu ajung încă pe acest cont și amintește pasul de configurare din README.

## 5. Ține evidența

Adaugă în `log/<an>-<luna>.md` un rezumat al rulării (facturi găsite, totaluri,
probleme) și fă commit + push pe branch-ul implicit al repo-ului, ca lunile
următoare să poată compara (ex. „luna trecută OpenAI a trimis factură, luna
asta nu — semnalează").
