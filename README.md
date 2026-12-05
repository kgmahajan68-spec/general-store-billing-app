# My General Store Android project

Android WebView wrapper for the supplied HTML app, with an offline barcode scanner integration using ZXing.

## Important
- This ZIP contains source code, not a compiled APK.
- Barcode scanning fills the product's SKU / Barcode field. During billing it finds a product by the saved barcode.
- The app's data is stored in its own Android WebView storage. Use Backup in the old browser app and Restore in the installed app to migrate records. Keep the old backup safe.
- The supplied prototype does not create GST-compliant tax invoices. This project does not add GST calculations or certify GST compliance.
- Building requires internet to download Android build dependencies. After installation, the app and scanner library are bundled locally; barcode scanning is designed to work offline.
- Test with sample data before using for real billing.

The GitHub Actions workflow is included at `.github/workflows/build-apk.yml`.
