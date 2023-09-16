Last time this page was updated on version: 0.7.5

If you think there are errors in this FAQ or improvements that could be made, please open an issue.

## Why should I care about privacy?
* You should read [this article](https://www.privacyguides.org/en/basics/why-privacy-matters/).

## How does GoofCord enhance user privacy?
1. **Blocking Tracking:** GoofCord prevents network requests to unwanted tracking URLs, including Youtube and Spotify embed tracking.
2. **User Agent Masking:** GoofCord changes your user agent to a standard Chrome profile, preventing Discord from detecting a custom client.
3. **Containerizing Discord**: GoofCord operates entirely within its standalone environment, ensuring Discord remains isolated within the app.

## Can encryption be addressed in any way?
* Yes, to a certain extent. An option exists in the form of the Vencord plugin called "InvisibleChat", allowing message encryption using a designated key. However, this requires all conversation participants to install the plugin and possess the encryption key. GoofCord also [plans](https://github.com/Milkshiift/GoofCord/wiki/Roadmap) on adding a more convenient native message encryption support. At present, using [Signal](https://www.signal.org/) might prove more user-friendly.

## Does GoofCord improve my security?
* At the time this was written (0.7.5) GoofCord does not do anything specific to improve security, though improvements are [planned](https://github.com/Milkshiift/GoofCord/wiki/Roadmap).

## What steps can I take personally to improve privacy and anonymity?
1. Use an encrypted DNS provider that blocks trackers and supports DoH like NextDNS or Quad9. [More about it.](https://www.privacyguides.org/en/dns/?h=dns)
2. Refrain from installing official Discord client on your mobile device. Alternatively, opt for a well-maintained custom mobile client that blocks trackers. You can find custom mobile clients in [this list](https://github.com/Discord-Client-Encyclopedia-Management/Discord3rdparties#mobile).
3. Limit the data you provide to Discord. Avoid phone verification, email verification, sharing your birthday, disclosing credit card details, etc.
4. Don't use Discord for personal, private messages. Discord can see everything you write.
5. Don't connect your accounts to Discord through "Connections" or specify them in "About me".
6. For those aiming to maintain full anonymity, using Discord through TOR **from the start** is recommended. However, remember that using your real IP address or sharing personal details such as phone numbers, email addresses, credit card numbers, or location in messages nullifies TOR's effectiveness. Respectable VPNs like Mullvad are also an option. [More about VPNs](https://www.privacyguides.org/en/vpn/)

Further reading:
* ["You should never use Discord and here's why" post by marouan1510](https://old.reddit.com/r/privacy/comments/rsxeee/you_should_never_use_discord_and_heres_why/)
* [Reddit search "Discord" on r/privacyguides](https://old.reddit.com/r/PrivacyGuides/search?q=discord&restrict_sr=on)
* [Private Payments](https://www.privacyguides.org/en/advanced/payments/)