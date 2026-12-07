# RB-04 · La impresora no imprime

| Campo | Valor |
|---|---|
| Categoría | Hardware / Impresión |
| Prioridad típica | P4 (un usuario). P3 si es la impresora de toda una planta |
| Nivel | N1 |

## Diagnóstico

1. **Alcance:** ¿le pasa a un usuario o a todos los que usan esa impresora?
   - **Todos:** el problema está en la impresora o en el servidor de impresión → pasos 2 y 3.
   - **Uno:** el problema está en su equipo → pasos 4 y 5.
2. **Impresora física:** encendida, sin atascos, con papel y tóner; sin errores en la pantalla.
3. **Red de la impresora:**
   ```cmd
   ping 192.168.10.50
   ```
   Abrir su página web de gestión para ver el estado y la cola.
4. **Cola de impresión del equipo** (PowerShell):
   ```powershell
   Get-Printer | Select-Object Name, PrinterStatus, PortName
   Get-PrintJob -PrinterName "Impresora-Planta2"
   ```
5. **Servicio de cola de impresión:**
   ```powershell
   Get-Service Spooler
   ```

## Resolución
| Causa | Solución |
|---|---|
| Trabajo atascado en la cola | `Get-PrintJob -PrinterName "Impresora-Planta2" \| Remove-PrintJob` |
| Servicio de cola bloqueado | `Restart-Service Spooler` (como administrador) |
| Impresora sin red | Revisar el cable o la IP de la impresora; si su IP ha cambiado, actualizar el puerto o reservarla en el DHCP |
| Controlador dañado | Quitar la impresora y volver a añadirla desde el servidor de impresión |

## Verificación
Imprimir una página de prueba con el usuario presente o en remoto.

## Cierre del ticket
- **Notas:** alcance, causa y acción.
- Si es hardware (fusor, atasco recurrente), registrar la avería y escalar al proveedor de mantenimiento con el número de serie.
