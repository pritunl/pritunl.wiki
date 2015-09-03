Chromebook support is available with an Enterprise subscription. This will allow users to download a zip archive containing an onc configuration file and p12 cert file. The user can then import these files on their Chromebook and connect to a Pritunl server. Because of the limitations and bugs with OpenVPN on Chrome OS it is best to create a separate server for Chromebook users. [Single sign-on](https://medium.com/pritunl-tutorials/pritunl-tutorial-41d4f67d491a) should also be used which will allow users to authenticate with the Pritunl server using their Google account and then download their keys. The onc configuration file can only include one hostname so it is best to use only one host with the server. If multiple hosts are used all the hosts must be online which can be done by setting the Replication Count. Below is a list of known limitations with OpenVPN on Chrome OS. With an Enterprise license a Chromebook link will be displayed on the key download dialog and user key download page. Instruct users to use the [Chromebook tutorial](https://medium.com/pritunl-tutorials/pritunl-tutorial-6618339e794f) when connecting.

#### Known Limitations

* Multiple hosts cannot be used unless all hosts are online with replication
* Chrome OS only supports one host in the configuration redundancy/failover won't be available
* Blowfish 256bit cipher cannot be used
* Bridged servers using TAP adapters cannot be used
* Device names wont be available
* Allow multiple devices should be disabled
* Configuration sync not available