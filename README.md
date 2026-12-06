<p align="center">
  <img src="assets/mythings-icon.png" alt="myThings app icon" width="120">
</p>

<h1 align="center">myThings</h1>

<p align="center">
  <strong>A private, encrypted locker for your photos, videos and documents on iPhone.</strong><br>
  Keep things in separate vaults, each opened by its own code.
</p>

<p align="center">
  Coming soon to the App Store<br>
  iPhone · Published by MinhDai LLC, Reno, Nevada
</p>

Source code is private. This repository is a product showcase.

## What it does

myThings is a private locker for your photos, videos and documents. You keep them in separate vaults, and each vault opens with its own code.

### Separate vaults

Create several vaults, and give each one its own code. Each vault shows only its own items.

### Encrypted on your iPhone

Everything you add is encrypted on the device before it's stored. Your codes are never sent anywhere.

### Face ID for admin

Manage your vaults from an admin area protected by its own code plus Face ID or your iPhone passcode.

### Import from Photos

Bring in photos, videos or whole albums, and optionally remove the originals from your library after import.

### Recovery key

Setup gives you a recovery key to write down, so you can get back in if you forget your admin code.

### No accounts, no tracking

No sign up, no ads, no analytics and no third party SDKs. MinhDai LLC never sees what you keep in it.

### Documents too

myThings holds PDFs and other documents alongside your photos and videos, encrypted on your iPhone like everything else. Open a document in the built in viewer, pinch to zoom in on the fine print, and page through files with several pages.

An empty vault offers sample photos and documents to try. They add five photo albums and an Important Documents album with six fictional PDFs, such as a passport specimen, a trust excerpt and a home insurance policy, each marked SAMPLE.

### Temporary items

After you add something, the Add to Album sheet lets you file it into an album, add a name or tags, or mark it Temporary if you only need it for a while.

When that date arrives, myThings shows a Time to clean up? reminder once the vault is open. You can keep an item or delete it. There is no notification, and nothing is deleted until you say so.

### Receipts, filed and ready at tax time

Share a receipt from Mail or Files straight into myThings. It's saved encrypted right away, without opening a vault. Next time you open Manage, file it into an album such as MinhDai Receipts › 2026, and myThings remembers your choice. At tax time, select the whole year and share it as separate files or as one zip for your tax preparer. Shared copies aren't encrypted, so myThings wipes its temporary copies afterward.

### Show Me! tour

A short four card tour walks you through the basics: your vaults, codes and Face ID, adding photos and documents, and keeping your recovery key safe. You can open it again any time.

## Screens

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-keypad.jpg" alt="myThings keypad screen" width="200"><br>
      <strong>Keypad</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-albums.jpg" alt="The Albums screen in a myThings vault with six albums: Food and Coffee, Travel, City, Animals, Nature and Important Documents" width="200"><br>
      <strong>Albums</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-documents.jpg" alt="The Important Documents album with six fictional sample PDFs, including a passport specimen" width="200"><br>
      <strong>Documents</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-pdf.jpg" alt="A fictional Passport Specimen PDF open in the myThings viewer, marked SPECIMEN" width="200"><br>
      <strong>Viewer</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-add-to-album.jpg" alt="The Add to Album sheet after importing a fictional lease confirmation, with a scrollable list of albums and a Tags field" width="200"><br>
      <strong>Add to Album</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-shot-cleanup.jpg" alt="The Time to clean up? reminder listing two fictional temporary items that are due, with Keep all, Delete all and Not now" width="200"><br>
      <strong>Clean up</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-tour-1.jpg" alt="Show Me! card 1 of 4: Create your vaults" width="200"><br>
      <strong>Show Me!</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-tour-4.jpg" alt="Show Me! card 4 of 4: Keep your recovery key safe" width="200"><br>
      <strong>Recovery key</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="assets/mythings-receipt-1.jpg" alt="The iOS share sheet for Apple Receipt.pdf with myThings in the app row" width="200"><br>
      <strong>Share a receipt</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-receipt-2.jpg" alt="New items in myThings: Apple Receipt.pdf ready to file into MinhDai Receipts, 2026" width="200"><br>
      <strong>File it</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-receipt-3.jpg" alt="The 2026 album in MinhDai Receipts with a notice that 1 item was filed into 2026" width="200"><br>
      <strong>In the album</strong>
    </td>
    <td align="center" width="25%">
      <img src="assets/mythings-receipt-4.jpg" alt="Share 11 items sheet with the choice of separate files or one zip" width="200"><br>
      <strong>One zip</strong>
    </td>
  </tr>
</table>

Screens show sample photos and fictional documents. Receipt screens show fictional test receipts.

## Status

Coming soon to the App Store.

myThings is not on the store yet. To hear when it launches, email [support@minhdai.io](mailto:support@minhdai.io?subject=Notify%20me%20when%20myThings%20launches).

## Pricing

**Free — $0**

Up to 200 items per vault, in every vault you create.

**myThings Pro — $2.99 per month**

Unlimited items in every vault. Auto renewing subscription through Apple; cancel any time in Settings.

The price is $2.99 USD per month, or the equivalent price shown in the App Store in your country. If Pro ends, your items stay in your vaults and remain yours. While a vault is above the free limit, you may not be able to add more items until you are under the limit or subscribe again.

## How it's built

myThings is a native SwiftUI app for iPhone, made by [MinhDai LLC](https://minhdai.io/mythings) in Reno, Nevada. Joe (MinhDung NguyenLe) designed it. A team of AI agents running in Grok Bot built it and did the QA, using Grok Build for the coding.

It is privacy-first. There is no myThings account and no sign up. Photos, videos, documents and codes stay on your iPhone. Everything you add is encrypted on the device with AES-GCM before it is stored in the app's private storage. Vault content is never uploaded to iCloud or to MinhDai LLC. Encryption keys are derived from your codes on the device with PBKDF2. Codes are not stored in readable form and are never sent anywhere. The app includes no ads, no analytics and no third party SDKs.

The admin key is kept in the iOS Keychain with this device only protection. Opening the admin area also takes Face ID, Touch ID or Optic ID, or your iPhone passcode if biometrics aren't available. iOS handles those checks. The app only receives a yes or no, and it never receives or stores your face or fingerprint data.

How you get back in if you forget your admin code depends on the recovery mode you chose. You can change it later in Manage. Standard, the default for new setups, keeps a recovery copy in your iCloud Keychain so you can set a new admin code on that iPhone after Face ID, Touch ID or Optic ID. Your iPhone passcode is not enough for that reset. The copy is created on your iPhone and synced by Apple. MinhDai LLC never receives it, cannot read it, and cannot use it to open your vaults. It is not a backup of your photos, videos or documents. Those stay on the iPhone that has the vaults. Maximum stores nothing in iCloud. The app shows a recovery key to write down, and that key is the only way back in. If you lose both your admin code and your recovery key, no one can open your vaults, including MinhDai LLC.

The app reads your Photos library only when you choose to import. You can move vaults to a new iPhone yourself. That transfer is encrypted, and MinhDai LLC does not receive or store it. Vaults are not backed up to iCloud. myThings Pro is an optional auto-renewing subscription sold through Apple. MinhDai LLC never receives your card number or billing details.

Read the [Privacy Policy](https://minhdai.io/mythings/privacy/) for the full account.

## Links

- Product page: [minhdai.io/mythings](https://minhdai.io/mythings)
- Privacy Policy: [minhdai.io/mythings/privacy](https://minhdai.io/mythings/privacy/)
- Terms of Use: [minhdai.io/mythings/terms](https://minhdai.io/mythings/terms/)
- MinhDai on GitHub: [github.com/minhdai-io](https://github.com/minhdai-io)
- Questions: [support@minhdai.io](mailto:support@minhdai.io)

© 2026 MinhDai LLC, Reno, Nevada
