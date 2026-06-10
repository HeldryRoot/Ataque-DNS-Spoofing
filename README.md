# Ataque-DTP-Vlan-Hopping

<img width="654" height="276" alt="image" src="https://github.com/user-attachments/assets/edfcc30b-66cc-4465-95dc-13ea7e5fda80" />

**LABORATORIO DE NETWORKING**

**DNS Spoofing — itla.edu.do**

_Documentación Técnica Profesional_

**Heldry Terrero**

Matrícula: 2025-0719

Materia: Seguridad de Redes

Fecha: Junio 2026

  
  

# Aviso de Uso Responsable

|   |
|---|
|**⚠  AVISO IMPORTANTE — LEA ANTES DE UTILIZAR ESTE MATERIAL**<br><br>Este proyecto fue desarrollado únicamente con fines educativos, académicos y de<br><br>laboratorio controlado, en el marco de la asignatura Seguridad de Redes del ITLA.<br><br>Los scripts, comandos y técnicas documentadas SOLO deben ejecutarse en:<br><br>   • Simuladores: PNetLab, GNS3, EVE-NG<br><br>   • Laboratorios internos de práctica académica bajo supervisión docente<br><br>   • Redes virtuales propias con autorización explícita<br><br>QUEDA ESTRICTAMENTE PROHIBIDO:<br><br>   • Usar este material en redes públicas, corporativas o de terceros sin autorización.<br><br>   • Interceptar, alterar o interrumpir comunicaciones sin consentimiento.<br><br>   • Aplicar estas técnicas con fines maliciosos o fraudulentos.<br><br>El uso indebido puede constituir un delito conforme a las leyes de ciberseguridad<br><br>de la República Dominicana y tratados internacionales vigentes.<br><br>El autor no se responsabiliza por el uso indebido de este material.|

  
  

# 1. Objetivo del Laboratorio

Realizar un ataque de envenenamiento DNS (DNS Spoofing / DNS Poisoning) sobre el dominio itla.edu.do para que apunte a un servidor web local controlado por el atacante (20.25.7.100), redirigiendo a la víctima a una página web falsa mediante una combinación de ARP Spoofing + DNS Spoofing.

# 2. Objetivo del Script

Interceptar las consultas DNS de la víctima (posicionándose como MitM mediante ARP Spoofing integrado en el mismo script) y responder con registros DNS falsos tipo A que apuntan itla.edu.do hacia la IP del atacante (20.25.7.100), donde se aloja un servidor web con contenido falso.

# 3. Información del Script

|**Campo**|**Valor**|
|---|---|
|Nombre archivo|HeldryTerrero_2025-0719_DNS_P1.py|
|Estudiante|Heldry Terrero|
|Matrícula|2025-0719|
|Materia|Seguridad de Redes|
|Interfaz|eth0 (default)|
|Plataforma|PNetLab — Kali Linux|
|Característica especial|ARP Spoofing integrado (no necesita script separado)|

# 4. Requisitos

## 4.1 Software

•        Python 3.7 o superior

•        Scapy 2.4.3: sudo apt install python3-scapy -y

•        Apache2 o Python HTTP server para el servidor web falso

•        Kali Linux con eth0 conectada al switch

•        Privilegios root (sudo)

## 4.2 Red

|**Dispositivo**|**IP**|**Rol**|
|---|---|---|
|Router|20.25.7.1|Gateway / DNS Resolver|
|SW1|20.25.7.2|VTP Server|
|SW2|20.25.7.3|VTP Client|
|Víctima (Win7)|20.25.7.10|Windows 7 — objetivo del ataque|
|Atacante (Kali)|20.25.7.100|Servidor web falso + atacante|

# 5. Parámetros del Script

|**Parámetro**|**Descripción**|**Ejemplo**|
|---|---|---|
|-i / --interface|Interfaz de red|eth0|
|-d / --domain|Dominio a falsificar (requerido)|itla.edu.do|
|-f / --fake-ip|IP falsa a retornar|20.25.7.100|
|-t / --target|IP de la víctima (requerido)|20.25.7.10|
|-g / --gateway|IP del gateway (requerido)|20.25.7.1|

# 6. Paso a Paso — Ejecución

|   |
|---|
|**Paso a Paso — Ejecucion del Ataque**<br><br>Paso 1: Crear la página web falsa de ITLA en Kali:<br><br>Paso 2:   mkdir /tmp/itla<br><br>Paso 3:   echo '<h1>ITLA FALSO - Heldry Terrero 2025-0719</h1>' > /tmp/itla/index.html<br><br>Paso 4: Iniciar servidor web (Terminal 1):<br><br>Paso 5:   cd /tmp/itla && sudo python3 -m http.server 80<br><br>Paso 6:   O usar Apache2: sudo systemctl start apache2<br><br>Paso 7: Ejecutar el script DNS Spoofing (Terminal 2):<br><br>Paso 8:   sudo python3 HeldryTerrero_2025-0719_DNS_P1.py -d itla.edu.do -t 20.25.7.10 -g 20.25.7.1<br><br>Paso 9: El script activa ARP Spoofing automaticamente y empieza a escuchar DNS.<br><br>Paso 10: En Windows víctima — verificar:<br><br>Paso 11:   nslookup itla.edu.do  (debe retornar 20.25.7.100)<br><br>Paso 12:   Abrir navegador: http://itla.edu.do  (debe mostrar página falsa)<br><br>Paso 13: Presionar Ctrl+C para detener — el script restaura ARP automáticamente.|

  
  
  
  

**Comandos de ejecución:**

# Comando principal

sudo python3 HeldryTerrero_2025-0719_DNS_P1.py -d itla.edu.do -t 20.25.7.10 -g 20.25.7.1

# Con interfaz específica

sudo python3 HeldryTerrero_2025-0719_DNS_P1.py -i eth0 -d itla.edu.do -t 20.25.7.10 -g 20.25.7.1

# Con IP falsa diferente

sudo python3 HeldryTerrero_2025-0719_DNS_P1.py -d itla.edu.do -f 20.25.7.100 -t 20.25.7.10 -g 20.25.7.1

# 7. Funcionamiento Técnico

## 7.1 Fase 1 — ARP Spoofing (integrado)

El script incluye ARP Spoofing integrado. Automáticamente:

•        Resuelve las MACs de víctima y gateway mediante ARP Request.

•        Envía ARP Reply a la víctima: 'El gateway 20.25.7.1 tiene mi MAC'.

•        Envía ARP Reply al gateway: 'La víctima 20.25.7.10 tiene mi MAC'.

•        Repite en un hilo daemon cada 2 segundos para mantener el envenenamiento.

•        Al terminar (Ctrl+C) restaura las tablas ARP originales automáticamente.

## 7.2 Fase 2 — DNS Spoofing

Con el atacante posicionado como MitM, captura todas las consultas DNS de la víctima. Cuando detecta una query para itla.edu.do construye una respuesta DNS falsa con:

•        ID de transacción: igual al de la query original (el cliente verifica este campo).

•        qr=1: indica que es una respuesta (no query).

•        aa=1: Authoritative Answer — mayor prioridad.

•        Registro tipo A: itla.edu.do → 20.25.7.100.

•        TTL=300: el cliente cachea la respuesta por 5 minutos.

•        Log: guarda cada spoofing en /tmp/dns_spoof.log.

## 7.3 Verificación del servidor web

El script verifica automáticamente si hay un servidor web activo en el puerto 80 antes de iniciar, alertando al usuario si necesita iniciar Apache2 o Python HTTP server.

  
  
  
  
  

# 8. Verificación del Ataque

|   |
|---|
|**Comandos para confirmar en Windows víctima**<br><br>nslookup itla.edu.do<br><br>  -> Debe retornar: Address: 20.25.7.100<br><br>ping itla.edu.do<br><br>  -> Debe hacer ping a 20.25.7.100<br><br>Abrir navegador Chrome/IE: http://itla.edu.do<br><br>  -> Debe mostrar la pagina web falsa del atacante<br><br>En Kali verificar el log:<br><br>  cat /tmp/dns_spoof.log|

# 9. Contramedidas

**Para protegerse contra DNS Spoofing se requiere una defensa en capas:**

## 9.1 Contra ARP Spoofing (base del ataque)

SW1(config)# ip dhcp snooping

SW1(config)# ip dhcp snooping vlan 1

SW1(config)# ip arp inspection vlan 1  
SW1(config-if)# ip arp inspection trust   ! Solo en uplinks confiables

  
  

## 9.2 Contra DNS Spoofing

•        Configurar DNSSEC en el servidor DNS: firma criptográfica de registros.

•        Usar DNS over HTTPS (DoH) en el cliente: cifra y autentica consultas.

•        Configurar DNS estático en la víctima apuntando directamente a 8.8.8.8.

•        Usar HTTPS en lugar de HTTP: el certificado SSL delata el sitio falso.

|   |
|---|
|**¿Por qué funciona la contramedida?**<br><br>Dynamic ARP Inspection (DAI) valida cada paquete ARP contra la tabla DHCP Snooping.<br><br>Sin ARP Spoofing el atacante no puede posicionarse como MitM.<br><br>Sin posición MitM el atacante no puede interceptar las consultas DNS.<br><br>DNSSEC añade firmas criptográficas que el cliente puede verificar.|

#   10. Conclusión

El ataque DNS Spoofing es altamente efectivo porque combina dos vulnerabilidades: la ausencia de autenticación en ARP y la ausencia de autenticación en DNS. El script demuestra ambas de forma integrada con un solo comando. La defensa más efectiva es DAI (previene el ARP Spoofing que hace posible el MitM) combinado con DNSSEC o DoH (autentica las respuestas DNS directamente).  
  
Link del Video de YouTube: [https://youtu.be/K1yMD8cWx4A](https://youtu.be/K1yMD8cWx4A)  
  
Link del GitHub:  https://github.com/HeldryRoot/Ataque-DNS-Spoofing.git
  

**Heldry Terrero — Matrícula: 2025-0719 — Seguridad de Redes — Junio 2026**
