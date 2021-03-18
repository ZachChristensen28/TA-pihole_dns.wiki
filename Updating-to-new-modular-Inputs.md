The included steps are only applicable if you have setup a modular input prior to version 1.3.0. Version 1.3.0 and later can follow the steps included in the [Modular Input Setup](https://github.com/ZachChristensen28/TA-pihole_dns/wiki/Modular-Input-Setup) Wiki.

## Steps

1. After updating to version 1.3.0 proceed to the Pihole DNS Add-on in Splunk Web.
1. Navigate to Configuration > Account (Tab)
1. Add a new account. Steps to create a new account can be found in the [Modular Input Setup](https://github.com/ZachChristensen28/TA-pihole_dns/wiki/Modular-Input-Setup) Wiki.
1. After creating a new account, navigate to Inputs.
1. On the existing Input, click Actions > Edit.
1. for the "Pihole Account" option, select the created account.
1. Click Update.

The existing Input should now function as expected. For any new inputs or accounts follow the instructions in the [Modular Input Setup](https://github.com/ZachChristensen28/TA-pihole_dns/wiki/Modular-Input-Setup) Wiki. 