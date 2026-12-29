# Guía reproducible · Fénix Infra Lab

**Estado:** procedimientos documentados / ejecución integral pendiente. No es un informe de despliegue. Los comandos y resultados siguientes son un plan de práctica; no constituyen salidas de terminal obtenidas.

[Volver al README](../README.md) · [Arquitectura inicial](../docs/arquitectura/arquitectura-inicial.md)

## Problema y objetivo

En una organización ficticia de 25 estaciones, centralizar identidades, resolución de nombres, acceso a recursos y recuperación ante fallas. Construir primero un entorno mínimo verificable; extenderlo después hacia archivos, auditoría, respaldos y Azure.

## Entorno y límites

- Hipervisor con red interna aislada (sin puente a redes empresariales ni publicación de puertos).
- Una VM Debian 13 amd64 recién instalada (2 vCPU, 2–4 GiB RAM y 25 GiB de disco, como configuración orientativa) y una VM Windows Pro/Enterprise con licencia válida (recursos según requisitos de esa versión).
- DC01: `10.20.0.10/24`; cliente inicial: `10.20.0.100/24`; DNS del cliente: `10.20.0.10`. Red de práctica `10.20.0.0/24`, dominio reservado `fenixlab.test`, realm `FENIXLAB.TEST`, NetBIOS `FENIXLAB`.
- Puerta de enlace `10.20.0.1` únicamente si el router de laboratorio existe. Usar IP fija para el piloto; DHCP y FS01 corresponden a fases posteriores.
- Para descargar actualizaciones, usar NAT controlado del hipervisor y desconectarlo antes de la fase AD cuando no sea necesario. No abrir LDAP, Kerberos, DNS o SMB al exterior.
- Antes de cambiar configuración, tomar una instantánea comprobable de cada VM nueva. La opción de volver atrás es restaurar esa instantánea solo en el laboratorio. No reutilizar servidores, cuentas, contraseñas o datos reales. No publicar archivos de base de datos AD, claves Kerberos, backups, contraseñas o capturas con secretos.

## LAB 01 · Base Linux y red

1. Instalar Debian mínimo desde la imagen oficial; configurar nombre corto `dc01` y nombre completo `dc01.fenixlab.test`. Configurar la IP anterior mediante el gestor de red de la VM. Conservar acceso por consola.
2. Registrar versión y conectividad con comandos de solo lectura:

~~~bash
cat /etc/os-release
hostnamectl
hostname -f
ip -br addr
ip route
timedatectl status
~~~

3. Configurar `/etc/hosts` de modo que el nombre FQDN y el corto resuelvan a la IP estática de la VM, no a la dirección de loopback. Conservar las entradas localhost. Comprobar:

~~~bash
getent hosts dc01.fenixlab.test
~~~

4. Mientras la red de descarga esté habilitada, instalar herramientas en la VM exclusivamente:

~~~bash
sudo apt update
sudo apt install samba-ad-dc winbind smbclient krb5-user dnsutils
dpkg-query -W samba-ad-dc winbind smbclient krb5-user dnsutils
~~~

Si el instalador pregunta por el realm de Kerberos, usar `FENIXLAB.TEST`.
5. Comprobar que los relojes de las dos VMs estén sincronizados con una fuente de tiempo confiable y que se comuniquen en el segmento aislado. No sustituir este control por desactivar mecanismos de seguridad.

**Criterio de aceptación (esperado):** la interfaz de DC01 tiene la IP asignada, el FQDN resuelve al DC, no hay conflictos de dirección ni de hora; las versiones de paquetes quedan anotadas.

## LAB 02 · Samba Active Directory y DNS

**Prerequisito:** LAB 01 aceptado; DC01 nuevo, sin datos o dominio previo. No volver a aprovisionar un AD existente.

1. Inspeccionar listeners/dependencias. Antes de provisionar, detener y deshabilitar en la VM nueva los servicios Samba de servidor independiente (`smbd`, `nmbd`, `winbind` si existen); el proceso AD DC suministrará los servicios necesarios. Resolver conflictos de puertos con el servicio correspondiente; no deshabilitar globalmente el firewall.

~~~bash
sudo ss -luntp
systemctl list-unit-files 'samba*' 'smbd*' 'nmbd*' 'winbind*'
# Solo en un DC nuevo; si están presentes:
sudo systemctl disable --now smbd nmbd winbind
sudo samba-tool domain provision --help
~~~

2. Conservar el `/etc/samba/smb.conf` generado por el paquete, si existe, en una copia privada con un nombre nuevo y moverlo fuera de esa ruta antes de provisionar (Samba generará su propia configuración). No mover la configuración si se trata de un entorno que no esté vacío.

3. Aprovisionar en modo interactivo, confirmar realm `FENIXLAB.TEST`, dominio `FENIXLAB`, rol `dc`, DNS `SAMBA_INTERNAL`. No asignar una contraseña por argumento ni registrar su valor; introducirla por la consola cuando se solicite. Para un reenviador DNS elegir un resolvedor del laboratorio previamente validado, nunca el mismo DC; si el entorno se mantiene aislado y no requiere resolución externa, no configurar un reenviador.

~~~bash
sudo samba-tool domain provision --interactive --use-rfc2307
~~~

4. Guardar una copia privada de `/etc/krb5.conf` antes de sustituir su contenido por el archivo Kerberos generado por Samba (normalmente `/var/lib/samba/private/krb5.conf`; comprobar la ruta indicada al provisionar). Configurar mediante el gestor de red activo que el DNS del DC sea él mismo (`10.20.0.10`), sin modificar a ciegas un `resolv.conf` administrado.
5. Confirmar configuración y arrancar:

~~~bash
sudo samba-tool testparm
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
systemctl is-active samba-ad-dc
sudo journalctl -u samba-ad-dc -n 50 --no-pager
~~~

6. Probar DNS y autenticación en el DC. La contraseña se solicita de forma interactiva; la salida de `kinit`/logs no se publica sin revisión.

~~~bash
dig @10.20.0.10 dc01.fenixlab.test A +short
dig @10.20.0.10 _ldap._tcp.fenixlab.test SRV +short
dig @10.20.0.10 _kerberos._udp.fenixlab.test SRV +short
kinit Administrator@FENIXLAB.TEST
klist
kdestroy
~~~

**Criterio esperado:** servicio activo, A del DC devuelve `10.20.0.10`, SRV LDAP y Kerberos apuntan al DC y se obtiene un ticket válido. Si alguna prueba falla, detener el avance y comprobar primero DNS, reloj, configuración y registros. Reiniciar la VM y repetir las pruebas antes de dar el LAB 02 por aprobado.

## LAB 03 · Cliente Windows y diagnóstico

**Prerequisito:** LAB 02 aprobado, Windows de laboratorio con edición compatible con AD; permisos de administrador local y cuenta de unión autorizada. Conectar solo el adaptador virtual aislado. Configurar DNS del cliente en DC01; no mezclar DNS públicos.

~~~powershell
ipconfig /all
Resolve-DnsName dc01.fenixlab.test -Server 10.20.0.10
Resolve-DnsName _ldap._tcp.fenixlab.test -Type SRV -Server 10.20.0.10
Test-NetConnection dc01.fenixlab.test -Port 389
~~~

Si las verificaciones previas pasan, ejecutar en Windows PowerShell elevado, exclusivamente en esta VM desechable. Usar la cuenta autorizada del laboratorio y suministrar credenciales de forma interactiva.

~~~powershell
Add-Computer -DomainName fenixlab.test -Credential (Get-Credential) -Verbose
~~~

Si la unión concluye correctamente, reiniciar desde Windows. Después:

~~~powershell
(Get-CimInstance Win32_ComputerSystem).Domain
Test-ComputerSecureChannel -Verbose
nltest /dsgetdc:fenixlab.test
~~~

Desde la VM DC, crear una cuenta de prueba de uso cotidiano (sin privilegios administrativos) mediante `sudo samba-tool user create usuario-prueba` e introducir la contraseña solo por la consola. Iniciar sesión con esa cuenta en el cliente y ejecutar `whoami`.

**Criterio esperado:** pertenencia a `fenixlab.test`, canal seguro verdadero y localización del DC; inicio de sesión válido del usuario normal. Una prueba de puerto aislada no demuestra que AD funciona.

| Síntoma | Causa a comprobar | Evidencia |
|---|---|---|
| No se localiza el DC | DNS de cliente incorrecto o registro SRV ausente | `ipconfig /all`, `Resolve-DnsName` |
| DNS funciona, no autentica | reloj, Kerberos, credenciales | `timedatectl`, `kinit`, registros locales |
| Canal seguro falso | relación dominio-equipo o conectividad | `Test-ComputerSecureChannel`, registros |
| Tras reinicio no hay servicio | unidad/arranque, dirección o dependencia | `systemctl is-active`, `journalctl` |

## LAB 04–06 · Extensión y continuidad propuesta

No hay documentación de ejecución aún. Siguientes entregables y pruebas previstas:

| Fase | Prueba de aceptación |
|---|---|
| Grupos y OUs | Usuario normal pertenece a su grupo; no obtiene permisos administrativos. |
| FS01 y recursos compartidos | Usuario autorizado lee/escribe solo donde corresponda; usuario no autorizado recibe denegación. Registrar tanto éxito como rechazo. |
| Auditoría | Un acceso permitido y un intento denegado quedan trazables en eventos de la VM. |
| Respaldo | Copiar datos ficticios a un destino independiente; registrar fecha, alcance y hash. |
| Recuperación | Restaurar en ruta o VM separada; comparar hash, permisos, identidad y accesibilidad, medir tiempo real. |

Para un AD no basta copiar su base de datos viva como si fuera un archivo cualquiera: usar el procedimiento de respaldo/recuperación de Samba compatible con la versión y ensayar en entorno separado. Consultar `samba-tool domain backup offline --help`, `samba-tool domain backup online --help` y `samba-tool domain backup restore --help` antes de diseñar esa fase. No conectar un DC restaurado al original sin plan de recuperación.

**Ensayo básico de recuperación de archivo (datos de prueba, no respaldo AD):**

~~~bash
work=$(mktemp -d)
mkdir "$work/original" "$work/backup" "$work/restored"
printf 'Fenix lab recovery test\n' > "$work/original/demo.txt"
cp -p "$work/original/demo.txt" "$work/backup/demo.txt"
cp -p "$work/backup/demo.txt" "$work/restored/demo.txt"
sha256sum "$work/original/demo.txt" "$work/restored/demo.txt"
cmp "$work/original/demo.txt" "$work/restored/demo.txt" &&
  printf 'Contenido recuperado coincide\n'
~~~

Este ensayo demuestra únicamente comparación de contenido en una ruta temporal; una copia local no protege ante pérdida del disco, y no verifica ACL ni recuperación de AD. Ejecutarlo en un entorno de práctica y medir tiempos si procede.

## Fase Azure · Diseño futuro (sin gasto ni despliegue)

Tras verificar los laboratorios locales, evaluar identidad administrada, conectividad híbrida, archivos, monitoreo y recuperación. Entra ID no sustituye automáticamente a AD DS; Microsoft Entra Domain Services ofrece servicios de dominio administrados para casos compatibles. Azure Files requiere elegir y probar una fuente de identidad compatible; VPN, monitorización y backups tienen requisitos y posibles costos. No se afirma que Samba AD esté integrado con Azure ni se crean recursos. Documentar arquitectura, alternativas, permisos, costos y retirada del entorno antes de ejecutar.

## Registro de evidencia

Completar una ficha por ejecución; no rellenar resultados por anticipado.

| Campo | Valor |
|---|---|
| Fecha y versión del repositorio | Pendiente |
| Versiones del SO y paquetes | Pendiente |
| Laboratorio / paso | Pendiente |
| Resultado esperado | Según criterio de aceptación |
| Resultado real y código de salida | No ejecutado |
| Resultado final | Pendiente |
| Incidente / causa / corrección | Pendiente |
| Evidencia revisada y anonimizada | Pendiente |

Nunca publicar dumps AD, tickets Kerberos, claves, contraseñas ni archivos de respaldo; usar solo salidas mínimas de comprobación y datos ficticios. Los resultados esperados no son evidencia de funcionamiento. Para aprobar el conjunto, ejecutar todos los pasos de aceptación y conservar evidencia reproducible.

## Referencias oficiales

- [Debian 13: guía de instalación](https://www.debian.org/releases/trixie/amd64/).
- [Debian: manual de samba-tool](https://manpages.debian.org/trixie/python3-samba/samba-tool.8.en.html) y [smb.conf](https://manpages.debian.org/trixie/samba-common-bin/smb.conf.5.en.html).
- [Microsoft Learn: unión a dominio](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/manage/join-computer-to-domain) y [Test-ComputerSecureChannel](https://learn.microsoft.com/es-es/powershell/module/microsoft.powershell.management/test-computersecurechannel?view=powershell-5.1).
- [Microsoft Learn: Entra Domain Services](https://learn.microsoft.com/en-us/entra/identity/domain-services/overview) y [Azure Files híbrido](https://learn.microsoft.com/en-us/azure/architecture/hybrid/azure-file-share).

## English summary

Reproduction guide for a fictional, isolated Debian/Samba AD and Windows lab. It covers baseline configuration, DNS and Kerberos checks, domain join and troubleshooting, and future backup/recovery and Azure architecture work. Procedures and expected acceptance criteria are documented; actual execution and evidence for the full lab remain pending.
