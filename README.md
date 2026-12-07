# Delete or Disable an Azure App Registration with PowerShell and the au2mator Self-Service Portal

A ready-to-use PowerShell service for the **au2mator Self-Service Portal**: delete an Azure (Microsoft Entra ID) App Registration or disable it, so nobody can sign in with it anymore. Owners or help desk staff request it in a portal form, au2mator starts the script in your Microsoft automation environment, and the result is reported back in the portal and by mail.

> Part of the au2mator **App Registration Management** solution - see [au2mator.com/premier-services](https://au2mator.com/premier-services/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme) for the complete bundle (request, approval, owner management, permissions, expiry notifications and reports).

## What it does

- **Delete**: deletes the App Registration (`DELETE /applications/{id}`). Microsoft Entra ID keeps it under *Deleted applications* for 30 days, so it can be restored.
- **Disable**: disables the Enterprise Application (service principal) of the App Registration (`accountEnabled = false`). Nobody can get a token for the app anymore, the App Registration itself stays. If the app has no service principal (it was never used), the script asks to use *Delete* instead.
- Takes the following input from the portal form: `c_AppReg`, `c_Action`, `c_Comment`.
- Sends the result mail to the requester and, optionally, to all owners of the App Registration (`$SendOwners`).
- Mails in English and German (language of the requester, fallback `EN`), via Microsoft Graph or SMTP.
- Writes a log file for every request, including the request ID and the service name.
- Fills the App Registration dropdown with the helper script `Question-GetAppRegs.ps1`.

## How it works

1. A user opens the service in the au2mator Self-Service Portal, selects the App Registration and the action and adds a comment. An approval step is optional (and recommended).
2. au2mator runs the PowerShell script and passes the form values as `c_*` parameters together with the au2mator Hook.
3. The script reads the App Registration and its owners with Microsoft Graph, then deletes or disables it.
4. The portal shows the result of the request; requester and owners get a mail.

## Requirements

- au2mator Self-Service Portal **5.0.8 or higher** (the script uses the au2mator Hook).
- An App Registration in Microsoft Entra ID for the script with these **Microsoft Graph application permissions** (admin consent):
  - `Application.ReadWrite.All` - read, delete and disable App Registrations / service principals.
  - Only for `Question-GetAppRegs.ps1` in the owner mode (see below): `User.Read.All` to read the apps owned by the requester.
- For result mails via Microsoft Graph: an App Registration with `Mail.Send` (application permission, ideally limited with an application access policy to the sender mailbox).
- Credentials for both App Registrations in Azure Key Vault (default), the au2mator credential store or Azure Automation variables (`$a2m_Authentication` = `KeyVault`, `Stored` or `Other`).
- Only for the owner mode of `Question-GetAppRegs.ps1`: the PowerShell module `ActiveDirectory` on the au2mator server (to resolve the requester's UPN).

## Input parameters of the portal service

| Parameter | Question type | Meaning |
|---|---|---|
| `c_AppReg` | PowerShell question `Question-GetAppRegs.ps1` | App Registration, format `Name (ObjectID)` |
| `c_Action` | Dropdown with the values `Delete` and `Disable` | Action |
| `c_Comment` | Text | Reason, shown in the result and the mails |

`Question-GetAppRegs.ps1` lists **all** App Registrations of the tenant when the au2mator service name ends with `(Admin)`, otherwise only the App Registrations **owned by the requester**. Create two services (owner and admin version) if you need both.

## Getting Started

1. [Install and download au2mator Self-Service Portal](https://click.au2mator.com/au2matorInstall/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme)
2. [Configure au2mator to run PowerShell scripts](https://click.au2mator.com/StartWithPowerShell/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme)
3. Download `AZURE - Delete or Disable App Registration.ps1` and `Question-GetAppRegs.ps1` and save them to your au2mator PowerShell script path (or import the service script as Azure Automation runbook).
4. Create the App Registration with the Graph permissions above and store its credentials (Key Vault secrets `AppRegManagement-clientID`, `AppRegManagement-clientSecret`, `AppRegManagement-tenantID`, or the file `AppRegManagementCred.xml` in your credential store).
5. Edit the variables at the top of both scripts: log path, `$a2m_PortalURL`, `$a2m_Authentication`, Key Vault name (`<YOUR-KEYVAULT>`), mail settings (`$a2m_SMTPSender`, mail credentials).
6. Create the service in au2mator with the questions `c_AppReg` (PowerShell question with `Question-GetAppRegs.ps1`), `c_Action` and `c_Comment`.
7. Test it with a test App Registration first.

The au2mator Self-Service Portal starts processes in your Microsoft automation engines: [System Center Orchestrator](https://au2mator.com/scorch-automation/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme), [Azure Automation](https://au2mator.com/azure-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme) and [PowerShell](https://au2mator.com/powershell-automation-self-service/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme).

## Version history

- v 1.0 Initial Release (07.12.2026), Code Template V 2.0

## FAQ

**Do I need au2mator to use this script?** The script is built for the au2mator Self-Service Portal. It expects the `c_*` form parameters and the au2mator Hook. You can reuse the Graph calls in your own PowerShell scripts.

**Can a deleted App Registration be restored?** Yes, for 30 days under *Microsoft Entra ID > App registrations > Deleted applications*.

**Where do I find more solutions like this?** On the [au2mator App Registration page](https://au2mator.com/application-registration/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme) and in the [au2mator GitHub organization](https://github.com/au2mator).

## Premier Services

au2mator is happy to support you with automation. More information: [au2mator.com/premier-services](https://au2mator.com/premier-services/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme)

## Contribute

Feel free to add features and find or fix bugs. [www.au2mator.com](https://au2mator.com/?utm_source=github&utm_medium=social&utm_campaign=AZURE_DeleteOrDisableAppReg&utm_content=Readme)

## License

MIT, see [LICENSE](LICENSE).
