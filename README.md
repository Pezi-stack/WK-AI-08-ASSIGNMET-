LangChain vs AutoGen — PDF generation

Files created:
- `LangChain_vs_AutoGen.html` — the comparative analysis and guidance (printable).
- `convert_html_to_pdf.ps1` — PowerShell script to convert the HTML to `LangChain_vs_AutoGen.pdf` using Word, wkhtmltopdf, or Chrome/Edge headless.

How to produce the PDF (Windows PowerShell):

1) Using the included PowerShell script (preferred if Word/wkhtmltopdf/Chrome is available):

```powershell
cd "c:\Users\naomy\OneDrive - Jebel Ali Manpower Services\Desktop\WEEK 8AI ASSGNMENT"
.\convert_html_to_pdf.ps1
```

2) If you have Microsoft Word installed, the script will use Word to save as PDF.
3) If you have `wkhtmltopdf` on PATH, the script will use it.
4) If you have Chrome or Edge installed, the script will try headless print-to-pdf.

Manual alternative:
- Open `LangChain_vs_AutoGen.html` in any browser and choose Print → Save as PDF.

If you want, I can run the conversion here if you grant permission to run PowerShell in the workspace (or tell me which conversion method you prefer and whether Word is installed).