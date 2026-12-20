# MP7b — Tracker de objetivos

Objetivo general: reproducir en laboratorio aislado un **Evil Twin contra WPA2-Enterprise mal
configurada**, capturar credenciales MSCHAPv2, detectarlo desde la defensiva, y demostrar que
**EAP-TLS con validación de CA + PMF** neutraliza el ataque.

Alcance/ética: SOLO red propia aislada del laboratorio, SSID y banda diferentes al resto del
edificio. COIP 229/234 + LOPDP. Conservar autorización escrita; eliminar credenciales al cierre.

## Objetivos específicos (manual 9.3)
- [x] **OE1** Evil Twin `Grupo3-Lab` montado; cliente capturado (intento de autenticación registrado).
- [x] **OE2** MSCHAPv2 capturado (alumno1) y crackeado: `password1` (hashcat m5500, cliente sin validar cert).
- [x] **OE3** Rogue AP detectado: SSID 802.1X Grupo3-Lab por BSSID c4:23:60:9d:45:0e (OUI Intel=NIC laptop, no AP), no inventariado. Evidencia paso3_deteccion_rogue.txt.
- [x] **OE4** Verificado en vivo: cliente EAP-TLS (valida CA) rechaza el AP falso (TLS `unknown ca`, EAP-FAILURE, sin fuga); cliente sin validar sigue filtrando. Evidencia paso4_eaptls_defensa.log.
- [x] **OE5** Plan integral de seguridad Wi-Fi en el reporte (sección Paso 5/OE5).

## Procedimiento (manual 9.6)
- [x] Paso 0 — Preparación: hostapd-wpe en imagen Docker **mp7b-wpe** (Kali), kismet instalado, T2U modo AP verificado, config evil_twin.conf listo.
- [x] Paso 1 — Evil Twin WPA2-Enterprise (hostapd-wpe/Kali-Docker, Intel wlan1, SSID Grupo3-Lab ch6).
- [x] Paso 2 — Captura 802.1X: user/challenge/response capturados; crack m5500 -> password1.
- [x] Paso 3 — Detección de rogue AP (BSSID OUI Intel, SSID 802.1X no inventariado). Evidencia guardada.
- [x] Paso 4 — Remediación verificada en vivo: cliente EAP-TLS rechaza el AP falso (`unknown ca`, sin fuga) vs cliente sin validar que sí filtra. Tabla 9.2 completa.
- [x] Paso 5 — Plan de hardening en el reporte.

## Entregables (manual)
- [x] Reporte PTES: reporte/MP7b_reporte.pdf (4 pág.) con Pasos 1-5, hallazgos+CVSS, Tabla 9.2 verificada, bibliografía.
- [x] Evidencia: MSCHAPv2 (hash m5500) + log hostapd-wpe + crack + detección rogue + log defensa EAP-TLS.
- [x] Tabla 9.2 (antes/después EAP-TLS) en el reporte; Cuadro/plan de hardening (sección Paso 5).
- [x] Bitácora con marcas de tiempo (reporte/bitacora.pdf, 1 pág.).
- [x] Guion de defensa (reporte/guion_defensa.pdf, 2 pág.) + script demo (salidas/demo_mp7b.sh, modos crack/defensa validados).

## Datos del entorno (plan)
- AP legítimo del escenario inicial: `Grupo3` reconfigurada a WPA2-Enterprise/PEAP (vía HTTP tplinkrouterc6u) — opcional, para contexto.
- Evil Twin: hostapd-wpe en el T2U (rtl8821au, modo AP OK), SSID de lab (p.ej. `Grupo3-Lab`), canal distinto.
- Cliente A: PEAP-MSCHAPv2 SIN validar cert (víctima). Cliente B: EAP-TLS con ca.crt+cliente1.p12 (defendido).
- Crack: hashcat -m 5500 (MSCHAPv2) / asleap.
- Certs disponibles: ../ca.crt, ../cliente1.p12.

## Herramientas (estado)
- [x] RTL8821AU soporta modo AP (iw phy: AP/start_ap/AP-VLAN).
- [ ] hostapd-wpe (AUR) — instalar con yay.
- [ ] asleap (AUR) — instalar con yay.
- [ ] kismet (AUR/repos) — instalar.
- [x] hashcat 8.1 (m5500 disponible).
- [x] yay disponible como helper AUR.

Ver [[mp7-wifi-lab-setup]].
