This page discusses scanning support for OpenToonz on the Linux platform. While we are waiting for support directly in the OpenToonz tool, Linux provides support via the SANE protocol for modern scanners.

# Dependencies

* Ubuntu 24.04 LTS 64-bit Linux

# Driverless Wi-Fi Scanning (sane-airscan)

Most modern Wi-Fi all-in-one printers and network scanners support driverless protocols out-of-the-box:

* eSCL (AirScan / Apple-compatible scanning)
* WSD (Microsoft Web Services for Devices)

Ubuntu 24.04 uses the [Ubuntu Package Manager for sane-airscan](https://www.google.com/goto?url=CAESdQHEIkXX_5riTC95A30zQGbsK1qg7qWFof86egOA9R5xsWApF_dxjoSDNSjOnk2ZisVzR0UFizXP5nKozUr1HTcXxYCASrXYGzh6unpk7ZlmYQHSMLJ3IdiaE0v8m0FpJOroD__aKX519kHH6A8dSeE1kzryFg) to automatically discover and communicate with these devices over your local Wi-Fi network. You can use default GUI apps like Document Scanner (simple-scan) or command-line tools like scanimage -L to see and use the device.

# Manual Configuration & Troubleshooting Steps

If Ubuntu 24.04 does not automatically see your Wi-Fi scanner, you can troubleshoot or configure it using these approaches:

* Install the AirScan package manually (if not already present):

`````
sudo apt update
sudo apt install sane-airscan
`````

• Check SANE device detection via the terminal:

`````
scanimage -L
`````

You should see something like:

`````
$ scanimage -L
device `escl:https://192.168.1.24:443' is a HP LaserJet MFP M234sdw (473506) platen,adf scanner
device `hpaio:/net/hp_laserjet_mfp_m232-m237?ip=192.168.1.24&queue=false' is a Hewlett-Packard hp_laserjet_mfp_m232-m237 all-in-one
device `airscan:e0:HP LaserJet MFP M234sdw (473506)' is a eSCL HP LaserJet MFP M234sdw (473506) ip=192.168.1.24, 2002:a161:f6a9:0:5e60:baff:fe47:3506
`````

* Manually specify a Wi-Fi scanner IP if automatic discovery (mDNS/Avahi) fails by editing /_etc/sane.d/airscan.conf_ or setting the device URL using environment variables as documented in the [SANE AirScan Manual Pages](https://www.google.com/goto?url=CAESgAEBxCJF11lD_jl2csbdj2f7jXzWZywzr5xgYI92OGIdOdXiuSnP_8y2BmISQA8ANeDORr2YM9xElnqdSG1R5UFqk9Tfm8yrgQaXmJbc8_u681QPdOx73xVk-UT01WIgfC4gb1NnSgOxHmNjxTa1dC8q_zr9l9VrFGA-sITHjgMW_Q).

* Vendor-specific drivers (Brother, Epson, HP, Canon): Brands like Brother, Epson, and HP provide Linux .deb drivers or specific SANE backends, though some older Epson or Canon setups on Ubuntu 24.04 may require matching libsane dependencies or legacy library packages.

# Tools

**XSane**: A full-featured graphical frontend for SANE (Scanner Access Now Engineers) providing granular color management, preview windows, and batch scanning. Install via

`````
sudo apt install xsane
`````