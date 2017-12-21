Documented also in issue [#3](https://github.com/rdbahm/Powershell-UcsApi/issues/3).

Looking for help to implement full support for the encryption used by UCS devices. Currently, some supporting functions have basic (but poor) HTTPS support. There are a few problems holding us back from full encryption support:
- For some APIs (Push in particular), using HTTPS appears to require that the machine running the UCS Module be part of the Skype for Business pool. (Not sure about for Open SIP mode)
- PowerShell's Invoke-WebRequest etc. has poor support for allowing the user to verify and allow a certificate which does not match the device's URL.
  - Polycom issues unique certificates to each device from their CAs (Certificates available at [http://pki.polycom.com/pki/](http://pki.polycom.com/pki/)) with the hostname set to the MAC address.
  - In some functions, I've implemented a function which temporarily adds the phone to the system HOSTS file so that the name check passes. This works only if the Polycom root or issuing CAs have been added to the system trusted root certificates store.
