**Here are a list of Frequently Asked Questions (FAQs).**

**Q0. What is the name, exactly?**

A0: The name is Passbook while it was originally named as "Passbook". Both names are abbreviation forms of "Password Book". The "Passbook", however may cause confusions as quite a few other apps have this name and function differently. As of version 2.0, Passbook has been the official name. 

**Q1. Why should I prefer Passbook to other Password Management tools?**

A1: We started building Passbook because we found the current password management tools could not meet our expectations. So we decided to get one of our own so that it can have all the essential functions in one single app. Compared to the existing tools, Passbook provides:

1. Automatic synchronization between devices using Google server. This also ensures you can get your data back if you change a new phone or reset your phone to factory.
2. Import/Export various kind of file, including aWallet exported CSV file (import only), Passbook CSV file and Passbook encrypted file.
3. Group your data by defining categories.
4. Add any kind of account without a template: you can always add or remove a field as you wish to contain exactly the information you want to save.
5. High security: Passbook uses [PKCS#5](http://en.wikipedia.org/wiki/PBKDF2) and 256 bits-key [AES](http://en.wikipedia.org/wiki/Advanced_Encryption_Standard) encryption to save your data.
6. Automatic password generation (not available in version 1.0.0): You do not need to think of a complex enough password any more.

Additionally, Passbook is build with the modern design pattern and it runs fluently on your devices.

**Q2. If my phone was lost, is it possible for others to crack my accounts and passwords?**

A2: Generally no. Passbook use the high security standard encryption algorithm to encrypt all the saved data and can survive the brute-force or dictionary-based attacks.

**Q3. If I forgot my master password, is there a way to recover the data?**

A3: No. Your master password is the only key to decrypt the saved data. There is no other way to decrypt the data for a recovery. So you do need to remember your master password carefully and correctly.

**Q4. I refresh another ROM to my Android device and I did not export any data, is it possible for me to get the previous data?**

A4: If you chose a synchronization server before you refresh your system, you can restore all your data to the last synchronized state by choosing that server. Passbook will automatically download the data and you need to use your original master password to unlock the accounts and passwords.

**Q5. Can I get the source code of Passbook?**

A5: Yes. Passbook is an open source application, and all the source code is available on [Github](https://github.com/zhuqianqian/Passbook)