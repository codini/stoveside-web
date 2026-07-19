# Wiring the invite form to a Google Sheet

The landing page has two "Request an invite" forms. Both POST the email to a
Google Apps Script Web App, which appends a row to a Sheet you own. No third-party
service, no server to run.

Until you finish this, the form still "works" on the page (shows the success
message) but **does not store anything** — it just logs a warning to the console.

## One-time setup (~5 min)

1. **Create the Sheet.** New Google Sheet, e.g. "Stoveside waitlist". Put headers
   in row 1: `Timestamp | Email | Source`.

2. **Open the script editor.** In the Sheet: **Extensions → Apps Script**.

3. **Paste this code** (replace anything already there), then save:

   ```javascript
   function doPost(e) {
     var lock = LockService.getScriptLock();
     lock.waitLock(30000); // avoid dropped rows on concurrent submits
     try {
       var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
       var p = (e && e.parameter) || {};
       sheet.appendRow([
         p.ts || new Date().toISOString(),
         p.email || '',
         p.source || ''
       ]);
       return ContentService
         .createTextOutput(JSON.stringify({ result: 'ok' }))
         .setMimeType(ContentService.MimeType.JSON);
     } finally {
       lock.releaseLock();
     }
   }
   ```

4. **Deploy.** Click **Deploy → New deployment**. Gear icon → **Web app**. Set:
   - **Execute as:** Me
   - **Who has access:** Anyone
   Click **Deploy**, authorize when prompted, and **copy the Web app URL**
   (it ends in `/exec`).

5. **Paste the URL into the page.** In `index.html`, find this line near the bottom:

   ```javascript
   var SCRIPT_URL = 'PASTE_YOUR_WEB_APP_URL_HERE';
   ```

   Replace the placeholder with your `/exec` URL. Commit and push.

## Notes

- The page POSTs with `mode: 'no-cors'`, so the browser can't read the response.
  That's expected — Apps Script can't send CORS headers, and we don't need the
  response. The row still lands in the Sheet. The page optimistically shows the
  success message.
- **Editing the script later:** after any code change, do **Deploy → Manage
  deployments → Edit → Version: New version → Deploy**, or the live URL keeps
  running the old code. The `/exec` URL itself stays the same.
- **Spam:** a public endpoint can be hit by bots. If it becomes a problem, add a
  hidden honeypot field to the form and reject rows where it's filled, or add a
  simple shared-secret check in `doPost`.
