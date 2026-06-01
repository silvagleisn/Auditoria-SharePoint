# Auditoria SharePoint Online

Script PowerShell para auditoria de usuários em sites SharePoint Online.

## Recursos

- Lista usuários dos sites SharePoint
- Consulta status da conta no Microsoft Entra ID
- Identifica contas ativas, desativadas e não encontradas
- Exporta resultado para CSV

## Pré-requisitos

```powershell
Install-Module PnP.PowerShell -Scope CurrentUser
Install-Module Microsoft.Graph -Scope CurrentUser
```

## Execução

```powershell
.\AuditoriaSharePoint.ps1 -TenantAdminUrl "https://SEUTENANT-admin.sharepoint.com"
