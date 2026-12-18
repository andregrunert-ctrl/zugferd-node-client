# zugferd-client

> Offizieller TypeScript & Node.js Client für die [E-Rechnung Cloud API](https://e-rechnung-cloud.de). Erstelle, erweitere und validiere rechtskonforme deutsche und europäische E-Rechnungen (**ZUGFeRD 2.2 / Factur-X & XRechnung**) nach **EN 16931**.

Zero Dependencies. Nativer `fetch`-Support (Node.js 18+, Bun, Deno, Next.js, Cloudflare Workers, Vercel, Browser).

---

## 📦 Installation

```bash
npm install zugferd-client
# oder
pnpm add zugferd-client
# oder
yarn add zugferd-client
```

---

## ⚡ Schnellstart

Du kannst die API sofort und ohne Registrierung mit unserem öffentlichen Test-Key `zg_test_ouroboros_001` nutzen:

### 1. ZUGFeRD 2.2 / Factur-X PDF/A-3 erstellen (TypeScript / ESM)

```typescript
import { ZugferdClient } from "zugferd-client";
import * as fs from "node:fs/promises";

const client = new ZugferdClient({
  apiKey: "zg_test_ouroboros_001" // Kostenloser Test-Key
});

async function main() {
  const pdfBytes = await client.generateInvoice({
    invoice_number: "RE-2026-001",
    issue_date: "2026-10-21",
    currency: "EUR",
    seller: {
      name: "Muster GmbH",
      street: "Hauptstraße 1",
      zip_code: "10115",
      city: "Berlin",
      country: "DE",
      vat_id: "DE123456789",
      iban: "DE12345678901234567890"
    },
    buyer: {
      name: "Kunde AG",
      street: "Industriestraße 4",
      zip_code: "80331",
      city: "München",
      country: "DE"
    },
    line_items: [
      {
        description: "IT-Beratung & Cloud-Services 2026",
        quantity: 10,
        unit_price: 120.0,
        tax_rate_percent: 19.0
      }
    ]
  });

  await fs.writeFile("rechnung.pdf", Buffer.from(pdfBytes));
  console.log("Valide ZUGFeRD-Rechnung erfolgreich gespeichert! 🎉");
}

main();
```

---

### 2. Reine XRechnung für Behörden (B2G XML) generieren

```typescript
const xmlString = await client.generateXRechnung({
  invoice_number: "XREC-2026-001",
  issue_date: "2026-10-21",
  currency: "EUR",
  buyer_reference: "04011000-1234512345-06", // Behörden Leitweg-ID (BT-10)
  seller: {
    name: "IT Solutions GmbH",
    street: "Musterstraße 42",
    zip_code: "10115",
    city: "Berlin",
    country: "DE",
    vat_id: "DE123456789",
    iban: "DE12345678901234567890"
  },
  buyer: {
    name: "Öffentlicher Auftraggeber (Behörde)",
    street: "Rathausplatz 1",
    zip_code: "28195",
    city: "Bremen",
    country: "DE"
  },
  line_items: [
    {
      description: "Dienstleistung nach DIN EN 16931",
      quantity: 1,
      unit_price: 150.0,
      tax_rate_percent: 19.0
    }
  ]
});

console.log(xmlString); // UN/CEFACT CII XML
```

---

### 3. E-Rechnung validieren (Zero-Data RAM Parsing)

```typescript
const validation = await client.validateInvoice(fileBytes, "rechnung.pdf");

if (validation.is_valid) {
  console.log("Rechnung ist EN-16931-konform:", validation.format_detected);
} else {
  console.error("Validierungsfehler:", validation.errors);
}
```

---

### 4. Leitweg-ID lokal prüfen & berechnen (ISO 7064 MOD 97-10)

```typescript
const result = ZugferdClient.calculateLeitwegId("04011000-1234512345-06");
console.log(result.is_valid); // true
console.log(result.region);   // Freie Hansestadt Bremen (04)
console.log(result.check);    // 06
```

---

## 🔑 Eigener API-Key & Produktion (Sofort-Upgrade ohne Abo)

Für produktive Rechnungen **ohne Test-Wasserzeichen** und mit vollem Rate-Limit (`100 Req/Min`) holst du dir deinen persönlichen API-Key (z. B. **100 Rechnungen für 10 € Prepaid – kein Abo!**) direkt unter [e-rechnung-cloud.de/#pricing](https://e-rechnung-cloud.de/#pricing):

```typescript
const client = new ZugferdClient({
  apiKey: process.env.ZUGFERD_API_KEY // zg_live_...
});
```

---

## 🔗 Live Tools & Integration Guides

* **[Kostenloser EN 16931 & ZUGFeRD Online-Validator](https://e-rechnung-cloud.de/validator):** PDF/A-3 & XML sofort im Browser prüfen (ohne Registrierung).
* **[Leitweg-ID Prüfer & Generator](https://e-rechnung-cloud.de/leitweg-id):** ISO 7064 MOD 97-10 Prüfziffer berechnen & Bundesland erkennen.
* **[Wissens-Hub & Praxis-Guides](https://e-rechnung-cloud.de/wissen):** Fehlercodes, Business Terms & Integrationen im Überblick.
* **[DATEV E-Rechnung & ZUGFeRD API Guide](https://e-rechnung-cloud.de/wissen/datev-e-rechnung-zugferd-api):** Belege nahtlos für Steuerberater & DATEV-Workflows erzeugen.
* **[XRechnung REST API Guide](https://e-rechnung-cloud.de/wissen/xrechnung-rest-api):** B2G-konforme CII-XML-Rechnungen automatisiert generieren.
* **[Interaktive API-Dokumentation (Swagger)](https://e-rechnung-cloud.de/docs):** Alle Endpunkte, Schemata & OpenAPI 3.1 Spezifikation.
* **[Offizielle Make.com App „E-Rechnung Cloud (ZUGFeRD & XRechnung)“](https://www.make.com/integrations):** Von Make verifizierte App in allen Zonen (*Create a ZUGFeRD invoice*, *Validate an e-invoice*, *Make an API call*) – [Make.com Anleitung](https://e-rechnung-cloud.de/tutorials/make-zugferd).

### 🛠️ Keine Zeit für eigenes Mapping? Schlüsselfertige Einrichtung zum Festpreis

Wir richten die ZUGFeRD- & XRechnung-Anbindung (EN 16931) für deinen Shop, dein ERP oder deinen Make-/n8n-Workflow schlüsselfertig ein – inklusive 3 validierter Musterrechnungen und 100 Dokumenten Startguthaben (Paket A ab 590 € / Paket B ab 1.190 €). **0 € Anzahlung:** Du zahlst erst, nachdem du deine fertige Ergebnis-Vorschau geprüft hast. Buchungsstart ab 01.01.2027 – [jetzt unverbindlich Januar-Slot vormerken](https://e-rechnung-cloud.de/#integrations-packages).

> 💡 **Nur einzelne Rechnungen ohne eigenen Code konvertieren oder prüfen?** [Direkt-Service auf Fiverr beauftragen →](https://www.fiverr.com/andre_grunert/convert-and-validate-pdf-invoices-into-german-zugferd-and-xrechnung)

---

## 🛡️ Rechtlicher Hinweis (§ 23 MarkenG)

ZUGFeRD ist eine eingetragene Marke der AWV e.V. Dieses Projekt ist unabhängig. Die Nennung der Marke erfolgt ausschließlich zur beschreibenden Angabe der Formatkompatibilität im Sinne von § 23 Abs. 1 Nr. 3 MarkenG.

---

## 📄 Lizenz

MIT License &copy; 2026 [E-Rechnung Cloud API](https://e-rechnung-cloud.de).
