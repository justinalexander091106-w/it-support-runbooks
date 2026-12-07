# RB-01 · Cuenta de Active Directory bloqueada

| Campo | Valor |
|---|---|
| Categoría | Acceso / Cuentas |
| Prioridad típica | P3 (un usuario sin acceso). P2 si afecta a varios usuarios a la vez |
| Nivel | N1 |

## Síntoma
El usuario indica "Tu cuenta está bloqueada" o "Usuario o contraseña incorrectos" aunque esté seguro de su contraseña.

## Diagnóstico

1. **Verificar la identidad del usuario** antes de tocar nada (llamada al número registrado, pregunta de seguridad o el procedimiento de la empresa).
2. Comprobar el estado de la cuenta:
   ```powershell
   Get-ADUser -Identity ana.lopez -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt, PasswordExpired |
       Select-Object Name, LockedOut, BadLogonCount, LastBadPasswordAttempt, PasswordExpired
   ```
3. Si se bloquea una y otra vez, buscar el origen en el controlador de dominio (**evento 4740** en el registro de Seguridad):
   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
       Where-Object { $_.Properties[0].Value -eq 'ana.lopez' } |
       Select-Object TimeCreated, @{n='Equipo';e={$_.Properties[1].Value}}
   ```
   Causas frecuentes: contraseña antigua guardada en el móvil (correo), en una unidad de red asignada o en una tarea programada.

## Resolución
```powershell
Unlock-ADAccount -Identity ana.lopez
```
Si además ha olvidado la contraseña, restablecerla y obligar a cambiarla:
```powershell
Set-ADAccountPassword -Identity ana.lopez -Reset -NewPassword (Read-Host -AsSecureString "Nueva contraseña temporal")
Set-ADUser -Identity ana.lopez -ChangePasswordAtLogon $true
```

## Verificación
El usuario inicia sesión correctamente y `LockedOut` vuelve a `False`.

## Cierre del ticket
- **Notas de trabajo:** cómo se verificó la identidad, la causa del bloqueo y la acción realizada.
- **Código de cierre:** Resuelto – Desbloqueo de cuenta.
- Si se repite, abrir un **problema** para investigar la causa raíz.
