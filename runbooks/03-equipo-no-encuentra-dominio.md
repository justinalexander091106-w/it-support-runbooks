# RB-03 · El equipo no encuentra el dominio

| Campo | Valor |
|---|---|
| Categoría | Red / Dominio |
| Prioridad típica | P3 (un equipo). P1 si ningún equipo encuentra el dominio |
| Nivel | N1 / N2 |

## Síntoma
"No se pudo contactar con un controlador de dominio", "La relación de confianza entre esta estación de trabajo y el dominio principal no se pudo establecer" o inicios de sesión muy lentos.

## Diagnóstico (de abajo arriba, como el modelo OSI)

1. **Capa física / enlace:** ¿hay cable o Wi-Fi? ¿El adaptador está activo?
2. **IP:**
   ```cmd
   ipconfig /all
   ```
   Si la IP es `169.254.x.x`, el equipo no ha recibido IP por DHCP. Revisa el **servidor DNS**: debe ser el controlador de dominio (`192.168.10.10`), **no** el router ni `8.8.8.8`.
3. **Conectividad:**
   ```cmd
   ping 192.168.10.10
   ```
4. **DNS del dominio:**
   ```cmd
   nslookup lab.local
   nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.local
   ```
5. **Canal seguro con el dominio** (PowerShell como administrador):
   ```powershell
   Test-ComputerSecureChannel -Verbose
   ```

## Resolución
| Causa | Solución |
|---|---|
| DNS mal configurado | Poner como DNS la IP del controlador de dominio y ejecutar `ipconfig /flushdns` |
| Relación de confianza rota | `Test-ComputerSecureChannel -Repair -Credential LAB\administrador` |
| Hora desincronizada (más de 5 minutos, Kerberos falla) | `w32tm /resync` |

## Verificación
`nslookup lab.local` responde con la IP del controlador de dominio y un usuario del dominio inicia sesión sin errores.

## Cierre del ticket
- **Notas:** prueba que falló, causa y acción.
- Si afecta a varios equipos a la vez, escalar a N2 como **incidencia mayor**: probablemente el problema está en el servidor DNS o DHCP.
