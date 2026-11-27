GREEN FRAMES NURSERY — RAVI QUOTATION WEBSITE
Open index.html in a browser, or use VS Code Live Server.
Select plants from the same category-wise list, set quantities and enter private unit prices in the quotation table.
Use Additional customer requirement for any plant not listed.
Print / Save PDF uses the browser print dialog. Share quotation opens WhatsApp to the entered customer number; Ravi must press Send.
This is a local prototype, not protected by login and not connected to a database. Do not publish this admin site publicly until authentication and secure hosting are added.

V4 adds an editable Bag size column (e.g. 7x8, 8x10, 25kgs) to quotation rows and custom items. It is included in print and WhatsApp quote text.

V5 invoice design: Print / Save PDF creates an A4 Green Frames Nursery invoice/quotation with the supplied nursery logo, Kadiyam address, contacts, email, customer details, invoice number/date, item name, bag size, quantity, unit price, amount, totals, amount in words and signature area. No GSTIN/HSN or tax claims are added because no tax registration details were provided.

V6: Separate Bill Details panel and Generate Bill PDF button. Seller details, optional GSTIN, received amount, signatory and terms are editable. HSN/SAC optional per item. GST is not calculated.

V7 fixes:
- Embedded Green Frames logo directly into the generated document so it is available in Print/PDF.
- Added an optional signature image upload; if no image is supplied, a visible signature line and signatory name print instead of a blank area.
- Quantity starts at zero/blank for catalogue entries and custom items.
- Generate Bill PDF and Print Quotation PDF now stop and show an error if any selected item has no positive quantity or no positive unit price.

V8: Added Ravi's supplied Green Frames Nursery stamp and handwritten signature as a preloaded transparent image in the invoice. The signature no longer needs to be uploaded each time. Default signatory name is Ravi Kumar and remains editable.

V9: Bill generator is now a separate fixed right-side icon that opens a slide-in panel. Bill-only discount amount can be entered and is deducted from the invoice total. Quotation PDF and WhatsApp quotation remain unchanged and do not include the bill discount.

V10 print fix:
- Printing the bill now hides the floating Bill icon and right-side Bill Generator panel, so the panel will not appear over the invoice.
- GSTIN is printed only when Ravi enters a non-empty GSTIN. If left blank, no GSTIN label or empty row appears.
- Quotation content and WhatsApp flow remain unchanged.

V11: Replaced the old invoice logo with the new customer-provided GF Green Frames Nursery logo (Save Trees • Save Water). The new logo is embedded in quotation and bill PDF output and included as green-frames-new-logo.jpg for future reuse.

V12 updates:
- Removed Ravi's signature block from quotation PDFs. The signature and stamp remain on invoices/bills only.
- Added Download Excel for quotations. It exports a UTF-8 CSV that opens in Microsoft Excel, with customer details, plant, bag size, quantity, unit price, line amount and grand total.
- WhatsApp prefilled message is now concise. Browser WhatsApp links cannot attach a file automatically; download the PDF or Excel and attach it manually in WhatsApp.

V13: Quotation print no longer shows Received or Balance rows. These payment rows remain on the bill/invoice only. Removed Srinivas and the second phone number from the seller contact details; Ravi's number is the only displayed nursery phone.
