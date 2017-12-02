# Documentation moved [here](http://dapper-plus.net/licensing)

## Dapper Plus - PRO License
Every month, a new monthly trial of the PRO Version is available to let you evaluate all its features without limitations.

Learn more about the **[PRO Version][pro_version]**

## Setup License from config file
The license name and key can be directly be added in the app.config or web.config file in the appSettings section.

```csharp
<appSettings>
	<add key="Z_Dapper_Plus_LicenseName" value="[licenseName]"/>
	<add key="Z_Dapper_Plus_LicenseKey" value="[licenseKey]"/>
</appSettings>
```

> ENSURE to always test the license the first time you setup it

## Setup License from code

Upon purchase completion, an email will be sent with your license key information.
```csharp
// using Z.Dapper.Plus; // Don't forget to include this.

string licenseName = //... PRO license name
string licenseKey = //... PRO license key

DapperPlusManager.AddLicense(licenseName, licenseKey);
```

> ENSURE to always test the license the first time you setup it

### Recommendation
- Use the config file to store your license name and license key.
- **Web App:** Use Application_Start in global.asax to activate your license.
- **WinForm App:** Use the main thread method to activate your license.
- **Win Service:** Use the OnStart method to activate your license

> The AddLicense must always be set before the first call to the library. Otherwise, the monthly trial will start.

Another way to check if your license is valid is simply adding an invalid license instead.

The following error should be raised:

> ERROR_001: The provided license key is invalid or trial period is expired. Please buy a product license or go to http://www.zzzprojects.com and download the latest trial version. License Count: 1

## How can I check if my license is valid?

The validate method allow you to know whether your license is valid or not.

```csharp
// CHECK for default provider (SQL Server)
string licenseErrorMessage;
if (!Z.Dapper.Plus.DapperPlusManager.ValidateLicense(out licenseErrorMessage))
{
    throw new Exception(licenseErrorMessage);
}

// CHECK for a specific provider
string licenseErrorMessage;
if (!Z.Dapper.Plus.DapperPlusManager.ValidateLicense(out licenseErrorMessage, ProviderType.MySql))
{
   throw new Exception(licenseErrorMessage);
}
```