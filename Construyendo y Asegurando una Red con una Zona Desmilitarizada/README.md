# Laboratorio de seguridad de red con DMZ

**Autor:** Brayan Funez

## Objetivo

Configurar una zona desmilitarizada (DMZ) en Cisco Packet Tracer para publicar un servidor web de forma controlada y proteger la red interna. El laboratorio utiliza un router Cisco ISR 2911, NAT estático por puerto para publicar HTTP y listas de control de acceso (ACL) para filtrar el tráfico entre la LAN, la DMZ y la red externa simulada.

## Contenido del proyecto

- **Actividad de Packet Tracer (`DMZ_PROJECT.pka`)**. Topología con un router, tres switches, dos equipos cliente y un servidor web en la DMZ.
- **Documentación de la práctica**. Plan de direccionamiento, configuración del NAT y de las ACL, y pruebas de conectividad y filtrado.

## Cómo probar el laboratorio

Abre la actividad en Cisco Packet Tracer. Desde `PC_Internal`, visita `http://192.168.2.10`. Desde `PC_External`, visita `http://192.168.3.1`. Ambas direcciones deben mostrar la página del servidor DMZ. Con las ACL aplicadas, el ping desde `PC_External` hacia `192.168.3.1` y desde `Web_DMZ` hacia `192.168.1.10` debe fallar.
