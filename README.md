# iphonese-ios16, gsm-iphone7 branch
iOS 16.1 on GSM iPhone 7!

And no, this is not for iPhone 5S.

This creates a custom iOS 16 restore IPSW for iPhone 7 (iPhone9,3 GSM) for tether upgrading unofficially.

# Requirements

A Mac/Hackintosh on a modern macOS version (preferably, macOS 14 and up).

At least 40-50GB of free space.

`python3` (used by the audio driver port, the one shipped with macOS / Xcode Command Line Tools is fine).

Common sense

# IPSWs needed

[iPhone 7 15.8.8 IPSW](https://updates.cdn-apple.com/2025FallFCS/fullrestores/122-77496/774C7319-F63C-4C05-9C6C-49F5F0966540/iPhone_4.7_P3_15.8.8_19H422_Restore.ipsw)

[iPhone 8 16.1 IPSW](https://updates.cdn-apple.com/2022FallFCS/fullrestores/012-93302/55AD63F9-AC84-4990-8CD8-4025CE5454DE/iPhone_4.7_P3_16.1_20B82_Restore.ipsw)

[iPad 7 16.1 IPSW](https://updates.cdn-apple.com/2022FallFCS/fullrestores/012-93231/050F934A-0BE1-4A3A-B383-7525E23CEDB1/iPad_10.2_16.1_20B82_Restore.ipsw)

Place these inside the downloaded repo.

# Usage

Assuming all IPSWs are present, here is the usage!

`chmod +x build-ipsw.sh`

`./build-ipsw.sh`

This is an incomplete project, and still has issues. Do not try this on a main device. Proof Of Concept.
