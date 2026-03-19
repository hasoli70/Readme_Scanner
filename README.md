[📷 Scanner Bolle — Documentazione completa progetto.md](https://github.com/user-attachments/files/26124585/Scanner.Bolle.Documentazione.completa.progetto.md)
SCANNER BOLLE — HOTEL ANTARES
Documentazione completa del progetto
=====================================

🔗 URL APP (salvalo come preferito sul telefono)
https://script.google.com/macros/s/AKfycbw6R_CcBfWI4RPoOmluco_4lymko0ZtC7imd34mSRWlNxenVfrNUEEOsnhiUhIE6_Y/exec

📬 Destinatario: direzione.antares@residencehotels.com
📎 Oggetto fisso: Scansione_bolle

=====================================
ARCHITETTURA
=====================================

- Google Apps Script (progetto: ScannerDdt) — backend + frontend
- Gmail oliver.hasler@gmail.com — mittente email
- Canvas API — elaborazione immagini lato browser

=====================================
FLUSSO OPERATIVO
=====================================

1. Apri URL sul telefono in Chrome
2. Tocca Fotocamera o Galleria
3. Seleziona 1-10 bolle
4. Premi Invia Bolle
5. Ogni foto viene elaborata (2500px, contrasto +40%, B&N, sharpening)
6. Email inviata a direzione.antares@residencehotels.com con allegato JPG

=====================================
CODICE GOOGLE APPS SCRIPT — Codice.gs
=====================================

function doGet() {
  return HtmlService.createHtmlOutputFromFile('index')
    .setTitle('Scanner Bolle')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}

function inviaFoto(p) {
  try {
    var b = Utilities.base64Decode(p.image.data);
    var imgBlob = Utilities.newBlob(b, 'image/jpeg', 'foto.jpg');
    var doc = DocumentApp.create('_tmp_' + Date.now());
    var body = doc.getBody();
    body.appendImage(imgBlob);
    doc.saveAndClose();
    var pdf = DriveApp.getFileById(doc.getId()).getAs('application/pdf');
    pdf.setName(p.image.name.replace(/\.jpg$/i, '.pdf'));
    GmailApp.sendEmail('direzione.antares@residencehotels.com', p.subject, p.body, {
      name: 'Scanner Bolle — Hotel Antares',
      attachments: [pdf]
    });
    DriveApp.getFileById(doc.getId()).setTrashed(true);
    return { success: true };
  } catch(e) {
    return { success: false, error: e.message };
  }
}

=====================================
MANUTENZIONE
=====================================

Per modificare:
1. Vai su script.google.com
2. Apri progetto ScannerDdt
3. Modifica Codice.gs o index.html
4. Ctrl+S
5. Esegui il deployment > Gestisci deployment > matita > Nuova versione > Salva

L'URL resta sempre lo stesso.

=====================================
Hotel Antares · Val Gardena · RESIDENCEHOTELS SPA
19/03/2026
