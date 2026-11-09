This page discusses ways to re-introduce scanning support in OpenToonz.

# Dependencies

* Ubuntu 24.04 LTS 64-bit Linux

# Driverless Wi-Fi Scanning (sane-airscan)

Most modern Wi-Fi all-in-one printers and network scanners support driverless protocols out-of-the-box:

* eSCL (AirScan / Apple-compatible scanning)
* WSD (Microsoft Web Services for Devices)

Ubuntu 24.04 uses the [Ubuntu Package Manager for sane-airscan](https://www.google.com/goto?url=CAESdQHEIkXX_5riTC95A30zQGbsK1qg7qWFof86egOA9R5xsWApF_dxjoSDNSjOnk2ZisVzR0UFizXP5nKozUr1HTcXxYCASrXYGzh6unpk7ZlmYQHSMLJ3IdiaE0v8m0FpJOroD__aKX519kHH6A8dSeE1kzryFg) to automatically discover and communicate with these devices over your local Wi-Fi network. You can use default GUI apps like Document Scanner (simple-scan) or command-line tools like scanimage -L to see and use the device.