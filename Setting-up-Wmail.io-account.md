This tutorial walks you through to create a wmail.io account (assuming you have received an invitation code for it).

### Step 1.

Either open [mail.whiteout.io](https://mail.whiteout.io) in your browser or the [Whiteout application](https://whiteout.io/#product). Click on the "Whiteout Mailbox" link in the bottom of the page to register for a new wmail.io account instead of using an existing e-mail address

![](https://cldup.com/iBLEBaLmNN.png)

### Step 2.

Fill the registration form and enter provided invitation code to proceed. **NB!** You need to enter your actual phone number as this number is validated via SMS

![](https://cldup.com/MQgXdO513a.png)

### Step 3.

Wait for the validation SMS to your phone and enter the code to proceed

![](https://cldup.com/gY9tI3KAuA.png)

### Step 4.

If you already have a PGP key generated for this e-mail address then you can click on the "import existing PGP key link". Probably you do not, so click on the "Generate new key" button

![](https://cldup.com/8XBl9SmjYX.png)

### Step 5.

Once the key is uploaded or generated depending on your previous selection, a backup code is presented. Write this code down for later. You need this code when you want to use Whiteout e-mail app in another device for this account.

![](https://cldup.com/TNgwAyvqYW.png)

### Step 6.

Enter the backup code provided in the previous step to proceed

![](https://cldup.com/M4g5Bhdafe.png)

### Step 7.

At this point your account is all set up and you should see some initial messages in the mailbox

![](https://cldup.com/n2aDR83G9D.png)

### Step 8.

You probably want to back up the newly generated PGP in case you want to use it in another PGP capable e-mail client. To export the key, click on the hamburger icon in top left of the page. Sidebar appears. Click on the "Account" item

![](https://cldup.com/eT2ArtdzTg.png)

### Step 9.

To save your private key to your computer click on the "Export keypair" button

![](https://cldup.com/1jdqSwkJgO.png)

### Next steps

If you want to use another e-mail client for your newly created wmail.io account, use the following account settings:

  * **Account** (both for IMAP and SMTP)
    * User name – your e-mail address, eg. "andris@wmail.io"
    * Password – the password you used to register your account
  * **IMAP Settings**
    * Hostname – **imap.wmail.io**
    * Port – **993**
    * Use TLS – **yes**
  * **SMTP Settings**
    * Hostname – **smtp.wmail.io**
    * Port – **465**
    * Use TLS – **yes**

As all incoming messages are PGP encrypted you need to have a PGP enabled e-mail client to read the messages. For decryption use the key exported in Step 9.