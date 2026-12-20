# MP7 — Auditoría de Seguridad en Redes Inalámbricas

Práctica de laboratorio de la asignatura **Redes Inalámbricas**. Auditoría ofensiva y defensiva
sobre una red Wi-Fi **propia y aislada** (`Grupo3`), siguiendo la metodología PTES.

> ⚠️ **Ámbito y ética.** Todo el trabajo se realizó sobre infraestructura propia del laboratorio,
> con autorización escrita del grupo, aislada del resto del edificio. Marco legal: COIP arts. 229/234
> y LOPDP. Las credenciales y capturas son de equipos de prueba creados para la práctica y se
> eliminan al cierre. **No reutilizar estas técnicas fuera de un entorno autorizado.**

## Entorno

- **SO:** CachyOS LTS (kernel 6.18)
- **Adaptador:** TP-Link T2U Plus — chipset `rtl8821au` (inyección e modo AP OK; `power_save OFF` obligatorio para RX)
- **CPU/GPU:** Intel i7-11370H · NVIDIA RTX 3050 Ti
- **Objetivo:** red `Grupo3` (WPA2-PSK CCMP), 2.4 GHz `10:5A:95:4F:90:0A` ch2 y 5 GHz `10:5A:95:4F:90:0B` ch149
- **Herramientas:** aircrack-ng, hcxdumptool/hcxtools, hashcat, reaver/wash, hostapd-wpe, kismet

## Estructura

```
MP7/
├── MP7a/                  Auditoría WPA2 / WPS / migración a WPA3
│   ├── OBJETIVOS.md       Tracker de objetivos y pasos (manual 8.x)
│   ├── capturas/          Reconocimiento y handshakes (.cap/.csv/.pcapng)
│   ├── salidas/           Logs y scripts de cada paso (paso0..paso7)
│   ├── img/               Figuras del reporte
│   └── reporte/           Reporte PTES, bitácora y guion de defensa (LaTeX + PDF)
├── MP7b/                  Evil Twin WPA2-Enterprise y defensa EAP-TLS
│   ├── OBJETIVOS.md       Tracker de objetivos y pasos (manual 9.x)
│   ├── conf/              Configuración hostapd-wpe (evil_twin.conf)
│   ├── capturas/          Evidencia de captura 802.1X y detección de rogue AP
│   ├── salidas/           Logs, resúmenes y scripts de demo (paso0..paso4)
│   └── reporte/           Reporte PTES, bitácora y guion de defensa (LaTeX + PDF)
├── ca.crt                 CA del laboratorio (para el cliente EAP-TLS defendido)
├── limitaciones_simulacion.tex/.pdf
└── Manual de Práctica.pdf Enunciado de la práctica
```

## MP7a — WPA2 / WPS / WPA3

Reconocimiento → captura de handshake 4-way → cracking (CPU vs GPU) → auditoría WPS → hardening con WPA3-SAE + PMF.

- **Handshake WPA2** capturado (4 EAPOL, 5 GHz ch149). El AP no expone PMKID.
- **Cracking:** aircrack-ng CPU (~12 k/s) vs hashcat GPU (~182 kH/s); PSK recuperada por ataque híbrido (derivada del SSID → débil).
- **WPS:** auditado; PIN del router expuesto, pero el adaptador corta en M3 (limitación documentada). WPS deshabilitado después vía HTTP.
- **Hardening:** migración a **WPA3-SAE + PMF** neutraliza deauth (+619 frames, 0 reconexiones) y elimina el hash crackeable.

## MP7b — Evil Twin (WPA2-Enterprise) y defensa EAP-TLS

Reproducción en laboratorio aislado de un **Evil Twin contra WPA2-Enterprise mal configurada**.

- **Ataque:** `hostapd-wpe` levanta un AP falso `Grupo3-Lab`; el cliente sin validar certificado filtra MSCHAPv2 → crackeado con `hashcat -m 5500`.
- **Detección (defensiva):** rogue AP identificado por BSSID con OUI de NIC (Intel) y SSID 802.1X no inventariado.
- **Remediación verificada en vivo:** el cliente **EAP-TLS con validación de CA** rechaza el AP falso (`unknown ca`, `EAP-FAILURE`, sin fuga); el cliente sin validar sigue filtrando.

## Reportes

Cada subpráctica incluye en `reporte/`:
- `MP7a_reporte.pdf` / `MP7b_reporte.pdf` — reporte PTES con hallazgos, CVSS y tablas.
- `bitacora.pdf` — bitácora con marcas de tiempo.
- `guion_defensa.pdf` — guion para la defensa oral.

Los `.tex` se compilan en Overleaf (o `latexmk -pdf`).

## Nota sobre archivos excluidos

Por seguridad **no se versionan** la clave privada del laboratorio (`cliente1.p12`), los hashes
MSCHAPv2 (`*.5500`), los archivos de credenciales crackeadas ni el hash WPA extraído
(`grupo3.22000`). Ver `.gitignore`.
