# Software Seguro 🛡️

Bienvenido mi repositorio de **Software Seguro**. Acá se centralizan los trabajos prácticos, reportes de laboratorio e investigaciones organizadas de forma modular.

---

## 📁 Estructura del Proyecto

```text
software-seguro/
├── README.md
├── Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/
│   ├── Objetivo_1_Mapeo_Logico/
│   │   ├── objetivo_1_mapeo_logico.md
│   │   └── diagrama_ventas.svg
│   ├── Objetivo_2_Laboratorios/
│   │   └── objetivo_2_laboratorios.md
│   ├── Objetivo_3_Handshake_TLS/
│   │   └── objetivo_3_handshake_tls.md
│   └── Objetivo_4_Instalacion_Proxy/
│       ├── objetivo_4_instalacion_proxy.md
│       └── captura_intercepcion.png
├── Modulo_I_Information_Gathering_y_Reconocimiento/
│   ├── Objetivo_1_puertos_y_servicios_esenciales/
│   │   └── objetivo_1_puertos_y_servicios_esenciales.md
│   ├── Objetivo_2_Escaneo_de_Red/
│   │   └── objetivo_2_escaneo_de_red.md
│   └── Objetivo_3_Reconocimiento_Cotidiano/
│       └── objetivo_3_reconocimiento_cotidiano.md
├── Modulo_I_Fundamentos_Herramientas_de_Interceptacion_y_Enumeracion_Activa/
│   ├── Objetivo_1_MITM_Local_Configuracion_y_Certificado_CA/
│   │   ├── objetivo_1_mitm_local_configuracion_y_certificado_ca.md
│   │   └── evidencia_*.png
│   ├── Objetivo_2_Manipulacion_Manual_de_Peticiones_Repeater/
│   │   ├── objetivo_2_manipulacion_manual_de_peticiones_repeater.md
│   │   └── evidencia_repeater_*.png
│   └── Objetivo_3_Automatizacion_y_Fuerza_Bruta/
│       └── objetivo_3_automatizacion_y_fuerza_bruta.md
├── Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/
│   ├── Objetivo_1_Estandarizacion_de_Vulnerabilidades/
│   │   └── objetivo_1_estandarizacion_de_vulnerabilidades.md
│   ├── Objetivo_2_Analisis_Triada_CIA/
│   │   └── objetivo_2_analisis_triada_cia.md
│   ├── Objetivo_3_Plantilla_Base_de_Reporte/
│   │   ├── objetivo_3_plantilla_base_de_reporte.md
│   │   └── plantilla_reporte.md
│   └── Objetivo_4_Primer_Reporte_Tecnico/
│       ├── objetivo_4_primer_reporte_tecnico.md
│       ├── objetivo_4_primer_reporte_tecnico.pdf
│       ├── evidencia_403.png
│       └── evidencia_404.png
├── Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/
│   ├── Objetivo_1_Caza_Pasiva_de_Configuraciones_Inseguras/
│   │   ├── objetivo_1_caza_pasiva_de_configuraciones_inseguras.md
│   │   ├── objetivo_1_caza_pasiva.pdf
│   │   └── evidencia_*.png
│   ├── Objetivo_2_Laboratorio_Asistencia/
│   │   ├── objetivo_2_laboratorio_asistencia.md
│   │   ├── objetivo_2_laboratorio_asistencia.pdf
│   │   ├── enumeracion_timing.py
│   │   └── evidencia_*.png
│   ├── Objetivo_3_Directory_Listing/
│   │   └── objetivo_3_directory_listing.md
│   └── Objetivo_4_Manejo_Inseguro_de_Errores/
│       └── objetivo_4_manejo_inseguro_de_errores.md
├── Modulo_II_Reporte_y_Brechas_Gestión_de_Sesiones_Autenticación_y_Control_de_Acceso/
│   ├── Objetivo_1_Auditoria_de_Cookies/
│   │   └── objetivo_1_auditoria_de_cookies.md
│   ├── Objetivo_2_Ingenieria_Inversa_JWT/
│   │   ├── objetivo_2_ingenieria_inversa_jwt.md
│   │   └── evidencia_token_local_storage.png
│   ├── Objetivo_3_Laboratorios/
│   │   └── objetivo_3_laboratorios.md
│   └── Objetivo_4_Ataque_Algoritmo_None/
│       └── objetivo_4_ataque_algoritmo_none.md
├── Modulo_III_Explotacion_Profunda_Vulnerabilidades_de_Inyeccion_SQLi/
│   ├── Objetivo_1_Inyeccion_Ciega_Blind_SQLi/
│   │   └── objetivo_1_inyeccion_ciega_blind_sqli.md
│   ├── Objetivo_2_Automatizacion_vs_Explotacion_Manual_sqlmap/
│   │   └── objetivo_2_automatizacion_vs_explotacion_manual_sqlmap.md
│   ├── Objetivo_3_Prepared_Statements/
│   │   └── objetivo_3_prepared_statements.md
│   └── Objetivo_4_Laboratorios/
│       └── objetivo_4_laboratorios.md
├── Modulo_III_Explotacion_Profunda_Cross_Site_Scripting_XSS/
│   ├── Objetivo_1_Evasion_de_Filtros_WAF_Bypass/
│   │   └── objetivo_1_evasion_de_filtros_waf_bypass.md
│   ├── Objetivo_2_Anatomia_del_DOM_XSS/
│   │   └── objetivo_2_anatomia_del_dom_xss.md
│   ├── Objetivo_3_Defensa_en_Profundidad_Encoding_y_CSP/
│   │   └── objetivo_3_defensa_en_profundidad_encoding_y_csp.md
│   └── Objetivo_4_Laboratorios/
│       └── objetivo_4_laboratorios.md
├── Modulo_III_Explotacion_Profunda_Manipulacion_de_Peticiones_CSRF_y_SSRF/
│   ├── Objetivo_1_Anatomia_de_un_Ataque_CSRF/
│   │   └── objetivo_1_anatomia_de_un_ataque_csrf.md
│   ├── Objetivo_2_SSRF_y_el_Peligro_en_la_Nube/
│   │   └── objetivo_2_ssrf_y_el_peligro_en_la_nube.md
│   ├── Objetivo_3_XSS_vs_CSRF/
│   │   └── objetivo_3_xss_vs_csrf.md
│   └── Objetivo_4_Laboratorios/
│       └── objetivo_4_laboratorios.md
└── Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/
    ├── Objetivo_1_Laboratorios/
    │   ├── objetivo_1_laboratorios.md
    │   ├── objetivo_1_laboratorios.pdf
    │   ├── recon_venta_de_autos.py
    │   └── race_el_analista.py
    ├── Objetivo_2_Manipulacion_Transaccional_Cantidades_Negativas/
    │   └── objetivo_2_manipulacion_transaccional_cantidades_negativas.md
    ├── Objetivo_3_Condicion_de_Carrera_Race_Condition/
    │   └── objetivo_3_condicion_de_carrera_race_condition.md
    ├── Objetivo_4_Punto_Ciego_de_los_Escaneres/
    │   └── objetivo_4_punto_ciego_de_los_escaneres.md
    └── Objetivo_5_Espejismo_del_Cifrado_en_el_Cliente/
        └── objetivo_5_espejismo_del_cifrado_en_el_cliente.md
```

---

## 🎯 Contenido por Módulos

### Módulo I

#### Introducción al Pentesting Web y Arquitectura HTTP

- [Objetivo 1 - Mapeo Lógico](Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/Objetivo_1_Mapeo_Logico/objetivo_1_mapeo_logico.md): Arquitectura, diagramas y análisis de componentes lógicos.
- [Objetivo 2 - Laboratorios](Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/Objetivo_2_Laboratorios/objetivo_2_laboratorios.md): Entregas prácticas e informes técnicos. Se podrá agregar una versión PDF en la misma carpeta.
- [Objetivo 3 - Handshake TLS](Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/Objetivo_3_Handshake_TLS/objetivo_3_handshake_tls.md): Análisis y comprensión del protocolo TLS.
- [Objetivo 4 - Instalación Proxy](Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/Objetivo_4_Instalacion_Proxy/objetivo_4_instalacion_proxy.md): Despliegue de proxy para análisis e intercepción de tráfico.

#### Information Gathering y Reconocimiento

- [Objetivo 1 - Puertos y servicios esenciales](Modulo_I_Information_Gathering_y_Reconocimiento/Objetivo_1_puertos_y_servicios_esenciales/objetivo_1_puertos_y_servicios_esenciales.md).
- [Objetivo 2 - Escaneo de Red](Modulo_I_Information_Gathering_y_Reconocimiento/Objetivo_2_Escaneo_de_Red/objetivo_2_escaneo_de_red.md).
- [Objetivo 3 - Reconocimiento Cotidiano](Modulo_I_Information_Gathering_y_Reconocimiento/Objetivo_3_Reconocimiento_Cotidiano/objetivo_3_reconocimiento_cotidiano.md).

#### Fundamentos: Herramientas de Intercepción y Enumeración Activa

- [Objetivo 1 - Man-in-the-Middle Local (Configuración y Certificado CA)](Modulo_I_Fundamentos_Herramientas_de_Interceptacion_y_Enumeracion_Activa/Objetivo_1_MITM_Local_Configuracion_y_Certificado_CA/objetivo_1_mitm_local_configuracion_y_certificado_ca.md).
- [Objetivo 2 - Manipulación Manual de Peticiones (Repeater)](Modulo_I_Fundamentos_Herramientas_de_Interceptacion_y_Enumeracion_Activa/Objetivo_2_Manipulacion_Manual_de_Peticiones_Repeater/objetivo_2_manipulacion_manual_de_peticiones_repeater.md).
- [Objetivo 3 - Análisis de Automatización y Fuerza Bruta](Modulo_I_Fundamentos_Herramientas_de_Interceptacion_y_Enumeracion_Activa/Objetivo_3_Automatizacion_y_Fuerza_Bruta/objetivo_3_automatizacion_y_fuerza_bruta.md).

### Módulo II

#### Reporte y Brechas: Metodología de Reporte Profesional y CVSS

- [Objetivo 1 - Estandarización de Vulnerabilidades (CVE y CWE)](Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/Objetivo_1_Estandarizacion_de_Vulnerabilidades/objetivo_1_estandarizacion_de_vulnerabilidades.md).
- [Objetivo 2 - Análisis de la Triada CIA](Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/Objetivo_2_Analisis_Triada_CIA/objetivo_2_analisis_triada_cia.md).
- [Objetivo 3 - Armado de Plantilla Base de Reporte](Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/Objetivo_3_Plantilla_Base_de_Reporte/objetivo_3_plantilla_base_de_reporte.md). Incluye la [plantilla de reporte](Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/Objetivo_3_Plantilla_Base_de_Reporte/plantilla_reporte.md).
- [Objetivo 4 - Primer Reporte Técnico Oficial](Modulo_II_Reporte_y_Brechas_Metodología_de_Reporte_Profesional_y_CVSS/Objetivo_4_Primer_Reporte_Tecnico/objetivo_4_primer_reporte_tecnico.md).

#### Reporte y Brechas: Errores de Configuración (Security Misconfiguration)

- [Objetivo 1 - Caza Pasiva de Configuraciones Inseguras](Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/Objetivo_1_Caza_Pasiva_de_Configuraciones_Inseguras/objetivo_1_caza_pasiva_de_configuraciones_inseguras.md).
- [Objetivo 2 - Laboratorio Asistencia](Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/Objetivo_2_Laboratorio_Asistencia/objetivo_2_laboratorio_asistencia.md): enumeración por canal lateral de temporización. Incluye el [PDF](Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/Objetivo_2_Laboratorio_Asistencia/objetivo_2_laboratorio_asistencia.pdf).
- [Objetivo 3 - Peligros del Directory Listing](Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/Objetivo_3_Directory_Listing/objetivo_3_directory_listing.md).
- [Objetivo 4 - Manejo Inseguro de Errores (Stack Traces)](Modulo_II_Reporte_y_Brechas_Errores_de_Configuración_Security_Misconfiguration/Objetivo_4_Manejo_Inseguro_de_Errores/objetivo_4_manejo_inseguro_de_errores.md).

#### Reporte y Brechas: Gestión de Sesiones, Autenticación y Control de Acceso

- [Objetivo 1 - Auditoría de Cookies y Banderas de Seguridad](Modulo_II_Reporte_y_Brechas_Gestión_de_Sesiones_Autenticación_y_Control_de_Acceso/Objetivo_1_Auditoria_de_Cookies/objetivo_1_auditoria_de_cookies.md).
- [Objetivo 2 - Ingeniería Inversa a JSON Web Tokens (JWT)](Modulo_II_Reporte_y_Brechas_Gestión_de_Sesiones_Autenticación_y_Control_de_Acceso/Objetivo_2_Ingenieria_Inversa_JWT/objetivo_2_ingenieria_inversa_jwt.md).
- [Objetivo 3 - Ejecución de los Laboratorios](Modulo_II_Reporte_y_Brechas_Gestión_de_Sesiones_Autenticación_y_Control_de_Acceso/Objetivo_3_Laboratorios/objetivo_3_laboratorios.md).
- [Objetivo 4 - Análisis del Ataque de Algoritmo "None"](Modulo_II_Reporte_y_Brechas_Gestión_de_Sesiones_Autenticación_y_Control_de_Acceso/Objetivo_4_Ataque_Algoritmo_None/objetivo_4_ataque_algoritmo_none.md).

### Módulo III

#### Explotación Profunda: Vulnerabilidades de Inyección (SQLi)

- [Objetivo 1 - El Arte de la Inyección Ciega (Blind SQLi)](Modulo_III_Explotacion_Profunda_Vulnerabilidades_de_Inyeccion_SQLi/Objetivo_1_Inyeccion_Ciega_Blind_SQLi/objetivo_1_inyeccion_ciega_blind_sqli.md).
- [Objetivo 2 - Automatización vs Explotación Manual (sqlmap)](Modulo_III_Explotacion_Profunda_Vulnerabilidades_de_Inyeccion_SQLi/Objetivo_2_Automatizacion_vs_Explotacion_Manual_sqlmap/objetivo_2_automatizacion_vs_explotacion_manual_sqlmap.md).
- [Objetivo 3 - La Única Mitigación Definitiva (Prepared Statements)](Modulo_III_Explotacion_Profunda_Vulnerabilidades_de_Inyeccion_SQLi/Objetivo_3_Prepared_Statements/objetivo_3_prepared_statements.md).
- [Objetivo 4 - Ejecución de los Laboratorios](Modulo_III_Explotacion_Profunda_Vulnerabilidades_de_Inyeccion_SQLi/Objetivo_4_Laboratorios/objetivo_4_laboratorios.md).

#### Explotación Profunda: Cross-Site Scripting (XSS)

- [Objetivo 1 - El Arte de la Evasión de Filtros (WAF Bypass)](Modulo_III_Explotacion_Profunda_Cross_Site_Scripting_XSS/Objetivo_1_Evasion_de_Filtros_WAF_Bypass/objetivo_1_evasion_de_filtros_waf_bypass.md).
- [Objetivo 2 - Anatomía del DOM XSS](Modulo_III_Explotacion_Profunda_Cross_Site_Scripting_XSS/Objetivo_2_Anatomia_del_DOM_XSS/objetivo_2_anatomia_del_dom_xss.md).
- [Objetivo 3 - Defensa en Profundidad (Encoding y CSP)](Modulo_III_Explotacion_Profunda_Cross_Site_Scripting_XSS/Objetivo_3_Defensa_en_Profundidad_Encoding_y_CSP/objetivo_3_defensa_en_profundidad_encoding_y_csp.md).
- [Objetivo 4 - Ejecución de los Laboratorios](Modulo_III_Explotacion_Profunda_Cross_Site_Scripting_XSS/Objetivo_4_Laboratorios/objetivo_4_laboratorios.md).

#### Explotación Profunda: Manipulación de Peticiones (CSRF y SSRF)

- [Objetivo 1 - Anatomía de un Ataque CSRF](Modulo_III_Explotacion_Profunda_Manipulacion_de_Peticiones_CSRF_y_SSRF/Objetivo_1_Anatomia_de_un_Ataque_CSRF/objetivo_1_anatomia_de_un_ataque_csrf.md).
- [Objetivo 2 - SSRF y el Peligro en la Nube (AWS/GCP)](Modulo_III_Explotacion_Profunda_Manipulacion_de_Peticiones_CSRF_y_SSRF/Objetivo_2_SSRF_y_el_Peligro_en_la_Nube/objetivo_2_ssrf_y_el_peligro_en_la_nube.md).
- [Objetivo 3 - XSS vs CSRF](Modulo_III_Explotacion_Profunda_Manipulacion_de_Peticiones_CSRF_y_SSRF/Objetivo_3_XSS_vs_CSRF/objetivo_3_xss_vs_csrf.md).
- [Objetivo 4 - Ejecución de los Laboratorios](Modulo_III_Explotacion_Profunda_Manipulacion_de_Peticiones_CSRF_y_SSRF/Objetivo_4_Laboratorios/objetivo_4_laboratorios.md).

#### Explotación Profunda: Lógica de Negocio y Validaciones

- [Objetivo 1 - Ejecución de los Laboratorios](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_1_Laboratorios/objetivo_1_laboratorios.md): Venta de autos (IDOR + canal lateral) y El analista (race condition). Incluye el [PDF](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_1_Laboratorios/objetivo_1_laboratorios.pdf).
- [Objetivo 2 - Análisis de Manipulación Transaccional (Cantidades Negativas)](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_2_Manipulacion_Transaccional_Cantidades_Negativas/objetivo_2_manipulacion_transaccional_cantidades_negativas.md).
- [Objetivo 3 - Anatomía de una Condición de Carrera (Race Condition)](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_3_Condicion_de_Carrera_Race_Condition/objetivo_3_condicion_de_carrera_race_condition.md).
- [Objetivo 4 - El Punto Ciego de los Escáneres Automatizados](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_4_Punto_Ciego_de_los_Escaneres/objetivo_4_punto_ciego_de_los_escaneres.md).
- [Objetivo 5 - El Espejismo del Cifrado en el Cliente (Frontend Encryption)](Modulo_III_Explotacion_Profunda_Logica_de_Negocio_y_Validaciones/Objetivo_5_Espejismo_del_Cifrado_en_el_Cliente/objetivo_5_espejismo_del_cifrado_en_el_cliente.md).
