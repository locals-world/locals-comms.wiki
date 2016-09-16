# Proof of Concept november 2015

In order to streamline our idea / vision, we chose to start building a prototype. We used polymer in the front end, MQTT to do the device to device communication and Firebase as a storage solution.
What we learned and set out to learn:

**Create an app that is 100% encrypted, where the user is owner of the data, and the network is decentralised** Before we got to know Ethereum, we were trying to build it on our own. Instead of a blockchain, we used localstorage objects with encryption to save the userobject. The hash of the object can prove the validity of the data, as we let our users validate the data and the hash. The hash is stored on the peers localstorage. When the userobject is updated, we broadcast an event, with the new hash. In this way the peers (validators) can check wether the data is still valid. 

**Create an easy to use interface with as little language as possible**
as we started out to build an app for our local community, we needed to support 174 languages (that's how many languages are spoken in Antwerp). We tried to design an interface that's as close to 100% language free as possible. This led to using graphics and symbols.

**See if people will validate each other using a QR code reader** in order to achieve device to device communication, we needed to come up with a battery-friendly solution to let the users device communicate. We chose MQTT, it's a lightweight and energy efficient protocol. To share public keys (and private keys for device synchronisation) we used a QR code renderer and native QR reader plugin. This is why we had to build the app as a native app (ios doesnt like qr code scanning in webview).

This resulted in version 0.0.1. 

We now are building towards version 0.1, using Ethereum, Whisper and IPFS (might become Swarm in the future).
