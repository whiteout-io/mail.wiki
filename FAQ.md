## Encryption and Security

### Where are the data encrypted and decrypted?

Whiteout provides genuine end-to-end encryption. When you compose a message the data are encrypted with your private key before they leave your computer. We do not have this key and can not read your messages.

### What exactly is encrypted?

The Whiteout Mail app encrypts your message body and all attachments. We do not encrypt metadata, especially sender and recipient name and address, and the subject line. This is not part of the OpenPGP standard that our application implements.

We plan to support new standards for secure email that also encrypt metadata in the future.

### What encryption is used?

The encryption is based on the OpenPGP standard and uses well-known and widely accepted algorithms, primarily AES and RSA. See [openpgp.org](http://www.openpgp.org) for further information on OpenPGP.

### Is browser-based security really possible?

The Whiteout Mail app runs on your computer, not on a server. It is deployed to your computer as a fully packaged application, in the case of the Chrome browser as a [Chrome Packaged App](https://developer.chrome.com/apps/about_apps.html).

### How do I know that this is secure?

We have specifically based our design on the OpenPGP standard, which is well understood by the security community. 

We have specifically not implemented any proprietary encryption or key management algorithms. We are continuously working with noted security experts who advise us on architecture and implementation of our software.

All encryption and decryption takes place on your computer in the Whiteout Mail app. The source code for the complete application is published [here](https://github.com/whiteout-io/mail-html5) for inspection and review by the international security community.

## Keys and Passphrases

### Where is my keypair stored and why can I export it?

Your keypair is stored locally on your computer. It is encrypted with your passphrase. You can export the keypair to a safe location of your choice (e.g. a USB flash drive) in order to install the Whiteout Mail app on another computer.

### Can I change my passphrase?

Unfortunately you can not change your passphrase at this time. This capability will come in a future release.

### How to do I use Whiteout Mail on a new computer?

When you install the app on a new computer it will know that there is a keypair for your email address and you can import your keypair.

## PGP

### How is this different from OpenPGP?

It isn’t. This is standard OpenPGP with the cryptography provided by the OpenPGP.js library used in many products and projects. Our development is focused on packaging this technology in an application that is very easy to use and that runs on desktop computers, tablets, and smartphones.

### I already have a PGP keypair. Can I use it?

The technology preview does not support this feature. This capability will come in a future release.

### Some of my friends already use PGP. What can I do?

The technology preview works only with our own public key server. Future releases will offer functionality to import keys from external users.

## Status and Roadmap

### Is it safe to use for critical content?

At this time this is “alpha” quality. Yes, we have been using it ourselves for a while and everything seems to work and, yes, we have done multiple security audits. But for the time being you may want to think twice before using it for really sensitive content.

### Which desktop operating systems and browser platforms will you support and when?

We support the stable version of Chrome running on Windows, Mac OS X, and on Chromebooks. Additional browsers are planned for the future.

### Which mobile platforms will you support and when?

We are working on packaging the Whiteout Mail app for the popular mobile platforms. Expect to hear more in the near future.

### Do I have to have a Gmail account to use Whiteout Mail?

The app uses IMAP to communicate with a wide variety of email servers. For the Technology Preview we only support Gmail and Google Apps for Business but support for additional IMAP providers is coming soon.

### I can only see whiteout mails but not any other emails in my folders. What's wrong?

During the technology preview you will only be able to see emails with the [whiteout] tag in the email's subject. We will remove this resctriction and enable viewing of all emails (encrypted as well as unencrypted) soon.

### Is this an open source project?

No. The Whiteout Mail application is not available under any open source license. We do, however, publish our source code for community inspection and review.

Note that our application contains [several open source libraries](https://github.com/whiteout-io/mail-html5#third-party-libraries). The work that we contribute to these libraries is of course available under the license of the specific library.

### Where do I report bugs and feedback?

Please send us your comments and ideas. We want to hear from you. Please send to [support@whiteout.io](mailto:support@whiteout.io?subject=Whiteout%20Product%20Feedback).

You can see a list of known problems [here](https://github.com/whiteout-io/mail-html5/issues).