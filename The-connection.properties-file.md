##connection.properties File

The _connection.properties_ file is located in the **_resources_** folder and contains the settings to connect to your Perfecto Continuous Quality Lab. These should be set once for all tests run by the package.

The basic values set in this configuration file include:
- __remote.server__ - provide the full URL of your Perfecto CQ Lab. For example, "ht<span>tps://</span>mobilecloud.onsite.perfectomobile.com/nexperience/perfectomobile/wd/hub".
- __remote.port__ - the _ip port_ used to connect to your CQ Lab. Usually, this value will be **80**.
- __driver.capabilities.user__ - your username for your CQ Lab.
- __driver.capabilities.password__ - your password for your CQ Lab .
- __driver.pluginType__ - identifies the Perfecto plugin used to open devices. This allows _Quantum_ to connect to the device open in the development plugin. Possible values are: _eclipse_ or _intellij_ (default).