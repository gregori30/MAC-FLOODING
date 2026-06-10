🛠️ Laboratorio: Ataque MAC Flooding en GNS3

Descripción
Este laboratorio demuestra un ataque de **MAC Flooding** utilizando **Kali Linux** en GNS3.  
El objetivo es llenar la tabla CAM del switch con direcciones MAC falsas, obligándolo a reenviar tráfico como si fuera un hub.

---

Topología
- **Switch Ethernet** → Dispositivo objetivo.
- **Kali Linux (atacante)** → Genera tramas con MAC aleatorias.
- **Router c7200 / VPCS** → Víctimas conectadas al switch.

---

Configuración del atacante
1. Guardar el script `mac_flooding.py` en Kali.  
2. Ajustar la interfaz de red (`iface = "eth0"`).  
3. Ejecutar:
   ```bash
   sudo python3 mac_flooding.py
 Comprobación del ataque
Antes del ataque: el switch reenvía tráfico solo a los puertos correctos.

Durante el ataque: la tabla CAM se llena y el switch reenvía todo como broadcast.

En Wireshark: se observan múltiples tramas con MAC de origen aleatorias.

 Mitigación en redes reales
Port Security → Limita el número de MAC por puerto.

Storm Control → Controla tráfico broadcast/multicast excesivo.

802.1X → Autenticación de dispositivos legítimos.

Ejemplo en Cisco IOS:

bash
Switch(config)# interface FastEthernet0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security violation shutdown
