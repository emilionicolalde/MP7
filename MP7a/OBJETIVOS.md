# MP7a — Tracker de objetivos

Objetivo: red `Grupo3` · BSSID `10:5A:95:4F:90:0A` · canal 2 · WPA2-CCMP
Entorno: CachyOS LTS 6.18, T2U Plus (rtl8821au, inyección OK), RTX 3050 Ti.

Estados: ⬜ pendiente · 🔄 en curso · ✅ hecho · ⚠️ con limitación/observación

## Objetivos específicos (manual 8.3)
- [✅] **OE1** Pre-engagement: línea base del entorno (salidas/paso0). Autorización escrita = doc del grupo.
- [✅] **OE2** Reconocimiento pasivo y activo (recon-01.csv: ~30 APs, Grupo3 identificada).
- [✅] **OE3** Handshake WPA2 capturado (4 EAPOL, 5GHz ch149). ⚠️ PMKID no expuesto por el AP.
- [✅] **OE4** Cracking aircrack CPU (~12 k/s) y hashcat GPU (~182 kH/s); PSK recuperada.
- [✅] **OE5** WPS auditado: Method 1 (PIN) activo, Router's PIN 71430287 expuesto; reaver recibe M1/M2 pero corta en M3 (limitación del adaptador). Documentado.
- [⬜] **OE6** Evil Twin / 802.1X (hostapd-wpe) — corresponde a MP7b.
- [✅] **OE7** Hardening demostrado: WPA3-SAE+PMF neutraliza deauth/captura/cracking; plan en reporte.
- [✅] **OE8** Reflexión ética y legal (LOPDP, COIP 229/234) en reporte + bitácora.

## Pasos del procedimiento (manual 8.6)
- [✅] Paso 0 — Línea base (salidas/paso0_linea_base.txt)
- [✅] Paso 1 — Monitor + reconocimiento (capturas/recon-01.csv/.cap)
- [✅] Paso 2 — Detección de WPS (salidas/paso2_wps_wash.txt: Grupo3 sin WPS)
- [✅] Paso 3 — Handshake (capturas/handshake_grupo3.cap, 4-way completo)
- [⚠️] Paso 4 — PMKID: intentado (hcxdumptool), AP no lo expone → documentado
- [✅] Paso 5 — Cracking CPU vs GPU (salidas/paso5_*); PSK=Grupo3abc vía híbrido
- [✅] Paso 6 — WPS-PIN auditado (Router's PIN expuesto); reaver corta en M3 por adaptador. WPS luego DESHABILITADO vía HTTP (verificado wash).
- [✅] Paso 7 — Migración WPA3-SAE+PMF: deauth descartada (+619 frames, 0 reconexión), sin hash crackeable (salidas/paso7_*)

## Tablas de datos (manual 8.7) — entregables
- [✅] Tabla 8.3 Redes auditadas (datos en recon)
- [✅] Tabla 8.4 Handshake vs PMKID (handshake sí, PMKID no)
- [✅] Tabla 8.5 Rendimiento de cracking (CPU 12k/s, GPU 182kH/s, híbrido OK)
- [✅] Tabla 8.6 Auditoría de WPS (Grupo3 sin WPS)
- [✅] Tabla 8.7 Antes/después WPA3-SAE (completa)

## Datos clave del entorno
- Objetivo Grupo3: BSSID 2.4GHz 10:5A:95:4F:90:0A (ch2) y 5GHz 10:5A:95:4F:90:0B (ch149); WPA2-PSK CCMP; PMF OFF; WPS OFF.
- Cliente de prueba reconecta en 5GHz con MAC randomizada (66:6D:A1:60:69:15).
- PSK: Grupo3abc (derivada del SSID → débil).
- CPU i7-11370H; GPU RTX 3050 Ti; T2U rtl8821au (power_save OFF obligatorio para RX).

## Evidencias capturadas
(se va llenando: capturas/*.pcap(ng)/*.cap/*.csv, salidas/*.txt, img/*)
