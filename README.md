# Facturescu — program de facturare gratuit cu RO e-Factura

**Program de facturare gratuit pentru Windows și Mac, care trimite facturile în RO e-Factura direct din SPV-ul firmei tale.**
Fără abonament, fără limită de facturi, fără cont la noi.

**[⬇ Descarcă Facturescu 1.0.0 de pe antreprenorilor.ro/facturescu](https://antreprenorilor.ro/facturescu)**

> Facturescu este construit de **[Antreprenorilor.ro](https://antreprenorilor.ro)** — programe, automatizări, CRM și agenți AI pentru firmele care vor să se digitalizeze. Vezi [toate soluțiile](https://antreprenorilor.ro/solutii) și [proiectele lansate](https://antreprenorilor.ro/proiecte).

| Sistem | Fișier | Cerințe |
|---|---|---|
| Windows | `Facturescu-Setup-1.0.0.exe` (≈ 84 MB) | Windows 10 sau 11, 64 de biți. Nu cere drepturi de administrator. |
| Mac cu procesor Apple | `Facturescu-1.0.0-mac-apple.zip` (≈ 99 MB) | Apple M1, M2, M3, M4 |
| Mac cu procesor Intel | `Facturescu-1.0.0-mac-intel.zip` (≈ 105 MB) | Mac Intel |

---

## De ce contează

Factura B2B trebuie trimisă în e-Factura în **5 zile lucrătoare** de la emitere. Factura netrimisă poate aduce o **amendă de 15% din valoarea ei**. La o factură de 10.000 lei, asta înseamnă 1.500 lei pierduți pentru un pas uitat.

Facturescu trimite factura automat în SPV la emitere și îți arată starea ei, ca să nu depinzi de memorie.

## Ce face

**Facturare**
- facturi și facturi storno, pentru plătitori și neplătitori de TVA;
- cote de TVA 21%, 11% și 0%, inclusiv TVA la încasare;
- datele clientului aduse de la ANAF după CUI;
- verificare la validatorul oficial ANAF înainte de emitere;
- produse salvate, cu cod CPV din lista oficială, trimis în XML-ul e-Factura.

**RO e-Factura (SPV)**
- trimitere automată din SPV-ul firmei tale;
- starea facturilor verificată la fiecare 15 minute;
- arhiva semnată de ANAF păstrată pe calculator;
- facturile primite de la furnizori aduse din SPV, cu PDF și XML, păstrate și după cele 60 de zile cât le ține SPV-ul.

**Încasări și contabilitate**
- chitanțe legate de facturi, cu suma scrisă în litere;
- export lunar pentru contabil într-o singură arhivă ZIP: facturi emise și primite, arhivele semnate de ANAF, chitanțe și registre pentru Excel.

**Aspect și organizare**
- trei modele de factură (Clasic, Modern, Compact), cu culoarea și logo-ul firmei și previzualizare;
- mai multe firme în același program, fiecare cu datele ei;
- trimiterea facturii PDF pe e-mail către client;
- copie de siguranță zilnică a bazei de date.

## Datele rămân la tine

Facturile nu trec prin serverele noastre. Totul se păstrează pe calculatorul tău, în **Documente/Facturescu**, unde se face și copia de siguranță zilnică.

Facturile se emit și fără internet. Trimiterea în SPV și verificarea stării au nevoie de conexiune.

## Conectarea la SPV, o singură dată

Ai nevoie de **certificatul digital calificat** al firmei și de acces în SPV pentru CUI-ul respectiv, ca reprezentant legal, persoană desemnată sau împuternicit.

1. Introduci CUI-ul firmei. Restul datelor vin de la ANAF.
2. Îți faci cont pe [www.anaf.ro/InregOauth/](https://www.anaf.ro/InregOauth/) (cu „/” la final) și îl activezi din e-mailul primit de la ANAF.
3. La **Editare profil Oauth** creezi profilul pentru Facturescu: denumire `Facturescu`, serviciul **E-Factura** și adresa de întoarcere (Callback URL) pe care ți-o arată programul. Apeși **Generare Client ID**.
4. Copiezi **Client ID** și **Client Secret** în Facturescu.
5. **Aștepți 10 minute**, până activează ANAF aplicația. Altfel conectarea dă eroarea „access_denied”.
6. Apeși **Conectează ANAF cu certificatul** și introduci PIN-ul tokenului. Conexiunea se reînnoiește singură.

Programul te ghidează pas cu pas.

## Instalare

**Windows** — rulezi `Facturescu-Setup-1.0.0.exe`. Dacă apare avertismentul SmartScreen, apeși **Mai multe informații → Rulează oricum**. Apare pentru că programul de instalare este nou.

**Mac** — dezarhivezi fișierul potrivit procesorului și tragi Facturescu în **Aplicații**. La prima pornire: clic dreapta → **Deschide** → confirmi. Pe versiunile noi de macOS: **Setări sistem → Confidențialitate și securitate → Deschide oricum**.

### Verificarea fișierelor descărcate

Sumele de control SHA-256 sunt în [`descarcare/SHA256SUMS.txt`](descarcare/SHA256SUMS.txt):

```
56342aa8d4bceb6d1e14f10e9e397bd68ddbb25f56a9d5da8e0aad4909f9d8bf  Facturescu-1.0.0-mac-apple.zip
b26859f5b27148dbdad9bb85a062e18e10f1aefbec072a573d51e53828818523  Facturescu-1.0.0-mac-intel.zip
0e7698f7601945cb73f9bf8d52dbff99a274c499580ca3e0b5a77a838df47237  Facturescu-Setup-1.0.0.exe
```

Mac: `shasum -a 256 Facturescu-1.0.0-mac-apple.zip` · Windows (PowerShell): `Get-FileHash .\Facturescu-Setup-1.0.0.exe`

## Termeni de utilizare

Folosirea programului înseamnă acceptarea [termenilor de utilizare](https://antreprenorilor.ro/facturescu/termeni): folosire liberă și gratuită, program oferit „așa cum este”, fără garanții.

## Ai nevoie de mai mult?

Facturescu arată ce construim la [Antreprenorilor.ro](https://antreprenorilor.ro): programe, automatizări și agenți AI făcuți pe procesele firmei tale. Dacă vrei facturarea legată de CRM, de magazinul online sau de alte sisteme ale tale, scrie-ne.

- Telefon: **0730 611 464**
- E-mail: **alexandru@antreprenorilor.ro**
- [Soluții pentru digitalizarea firmei](https://antreprenorilor.ro/solutii)
- [Proiecte realizate](https://antreprenorilor.ro/proiecte)
- [Diagnostic gratuit al firmei tale](https://antreprenorilor.ro/diagnostic)
- [antreprenorilor.ro/contact](https://antreprenorilor.ro/contact)

---

## English

**Facturescu** is a free invoicing app for Windows and macOS that sends invoices to Romania's **RO e-Factura** system directly from your company's own SPV account. No subscription, no invoice limit, no account with us. Invoices never pass through our servers; all data stays on your computer.

Features: invoices and credit notes (21%, 11%, 0% VAT, cash-basis VAT), company data pulled from ANAF by tax ID, pre-issue validation with the official ANAF validator, automatic e-Factura submission with status checks every 15 minutes, supplier invoices imported from SPV, receipts, monthly accountant export (ZIP with Excel registers), three invoice templates, multiple companies, daily backup.

Download: **[antreprenorilor.ro/facturescu](https://antreprenorilor.ro/facturescu)** · Windows 10/11 64-bit, macOS on Apple silicon and Intel · [Terms of use](https://antreprenorilor.ro/facturescu/termeni)

Built by **[Antreprenorilor.ro](https://antreprenorilor.ro/en)** — custom software, automations, CRM and AI agents for companies going digital. See our [solutions](https://antreprenorilor.ro/en/solutions), [projects](https://antreprenorilor.ro/en/projects) or get a [free assessment](https://antreprenorilor.ro/en/free-assessment).

---

Facturescu este oferit de **SAI GRUP INT SRL** (CUI RO26681356) prin [Antreprenorilor.ro](https://antreprenorilor.ro).
