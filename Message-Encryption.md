This page will help you set up message encryption and answer some questions along the way.    
[Stegloak](https://github.com/KuroLabs/stegcloak) is used for encryption.

## Warning
The ideal use of message encryption is in a private server, as it doesn't solve the Alice-Bob-Warden problem. Even though the encoded secret cannot be deciphered, the Warden (middle-man) knows some secret communication took place. If it is a problem, using something like the "Invisible Chat" Vencord plugin can prove more useful as it is designed for encrypting single messages with custom covers.

## Step-by-step guide on how to enable message encryption
1. Open GoofCord settings. This can be done with the topmost button in the Discord settings, or with a `Ctrl+Shift+'` key combination.
2. In the "Script loader and script settings" category specify your passwords. They should be split up by commas, like this: `HelloWorld, test`.
3. (Optional) Specify a cover message. People without the password will see this message.
4. Fully restart GoofCord. This can be done with `Ctrl+Q` or through the tray icon.
5. Press F10 to activate message encryption. A lock icon will appear near the top left corner, this indicates that the message encryption was enabled. You can deactivate encryption mode by pressing the F10 button again.
6. If you have multiple passwords you can cycle through them with F9, your next encrypted message will be sent with this password.    
    
That's it! Your message encryption should now be working.

## Passwords
Password is a string of characters without spaces your messages will be encrypted and decrypted with. They are stored encrypted and securely with an OS key chain.    
A password should have at least 8 characters and include both upper and lower-case letters, numbers, and symbols. An ideal password would be something like this: `SuS;XW'R%qiCNi|@#lH)`    
### You should have a backup of your passwords in some safe place because GoofCord settings are not super permanent and may get deleted or overwritten. You won't be able to access the encrypted messages content without a password    