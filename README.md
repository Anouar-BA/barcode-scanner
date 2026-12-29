# Barcode Scanner
Single-page web app that reads barcodes and QR codes with the phone camera or from a photo, keeps a history and exports it to CSV.

Everything is in `index.html`; images are processed on the device.

To host it: repository Settings > Pages > Deploy from a branch > main / root.
(GitHub Free requires the repository to be public for Pages.)

Decoding uses [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 2.2.4 (MIT), built on ZXing-C++ (Apache-2.0).
