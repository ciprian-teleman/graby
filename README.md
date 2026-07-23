# graby — colector lunar de facturi

Automatizare care, pe data de 1 a fiecărei luni, adună facturile de la furnizorii
de servicii (OpenAI, Anthropic, Supabase, DeepL etc.) din Gmail și pregătește un
**draft de email** către contabilă, cu facturile atașate/linkuite și un sumar
(furnizor, sumă, dată). Draftul nu pleacă singur — îl verifici și apeși Send.

## Cum funcționează

1. O rutină programată (Claude Routine) se declanșează pe 1 ale lunii, dimineața.
2. Sesiunea Claude citește `config.yaml` și urmează pașii din `RUNBOOK.md`:
   caută în Gmail facturile lunii precedente, extrage sumele, compune draftul.
3. Rezultatul: un draft în Gmail către contabilă + un raport scurt (ce s-a găsit,
   ce lipsește).

## Configurare

Totul se schimbă din [`config.yaml`](config.yaml): adresa contabilei, lista de
furnizori, modul de trimitere (draft vs. automat).

## Pas necesar o singură dată (important)

Facturile furnizorilor trebuie să ajungă în contul Gmail conectat la Claude.
La momentul creării acestui repo, **niciun furnizor nu trimitea facturi pe acest
cont**. Setează adresa acestui cont ca email de facturare la fiecare furnizor:

| Furnizor  | Unde se setează |
|-----------|-----------------|
| OpenAI    | platform.openai.com → Settings → Billing → Billing preferences → Billing email |
| Anthropic | console.anthropic.com → Settings → Billing → Billing email |
| Supabase  | supabase.com/dashboard → Organization → Billing → Billing email |
| DeepL     | deepl.com/account → Plan → date de facturare / email |

Alternativ, dacă facturile vin pe altă adresă, setează acolo un forward automat
către contul conectat (în Gmail: Settings → Forwarding, cu filtru pe expeditori).
