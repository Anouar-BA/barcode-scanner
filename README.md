# Finance Scan
Purchases and budget tracking with a barcode scanner tab, in one installable web app.

- `index.html`: Achats and Budget screens (copied from the Budget app) plus the Scan tab
- `scan.html`: barcode scanning, shopping list and products; "Add to Budget" records a purchase

Data is stored in the browser and shared with the original Budget app on the same site.

Decoding uses [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 2.2.4 (MIT), built on ZXing-C++ (Apache-2.0).
