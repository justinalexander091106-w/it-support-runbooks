# RB-02 · Usuario sin acceso a una carpeta compartida

| Campo | Valor |
|---|---|
| Categoría | Acceso / Permisos |
| Prioridad típica | P3 |
| Nivel | N1 (diagnóstico) / N2 (cambio de permisos) |

## Síntoma
"Acceso denegado" al abrir `\\SRV-DC01\RRHH`, o la unidad de red no aparece.

## Diagnóstico

1. **¿Debe tener acceso?** Un permiso nuevo es una **petición**, no una incidencia: necesita la aprobación del responsable de la carpeta.
2. Comprobar a qué grupos pertenece el usuario:
   ```powershell
   Get-ADPrincipalGroupMembership -Identity pedro.ruiz | Select-Object Name
   ```
3. Comprobar los permisos de la carpeta (modelo AGDLP: usuario → `GG_Departamento` → `DL_Recurso_Permiso`):
   ```powershell
   Get-Acl \\SRV-DC01\RRHH | Select-Object -ExpandProperty Access | Select-Object IdentityReference, FileSystemRights
   ```
4. Comprobar los permisos del recurso compartido:
   ```powershell
   Get-SmbShareAccess -Name RRHH    # ejecutar en el servidor
   ```
   Recuerda: se aplica el permiso **más restrictivo** entre el del recurso compartido y el NTFS.

## Resolución
Con la aprobación registrada en el ticket, añadir el usuario a su **grupo global**, nunca directamente en la carpeta:
```powershell
Add-ADGroupMember -Identity GG_RRHH -Members pedro.ruiz
```

## Verificación
La pertenencia a un grupo se aplica al **iniciar sesión**: el usuario debe cerrar sesión y volver a entrar (o ejecutar `klist purge` y reconectar). Después debe poder abrir la carpeta.

## Cierre del ticket
- **Notas:** quién aprobó el acceso, grupo al que se añadió y verificación con el usuario.
- **Código de cierre:** Resuelto – Permisos concedidos.
