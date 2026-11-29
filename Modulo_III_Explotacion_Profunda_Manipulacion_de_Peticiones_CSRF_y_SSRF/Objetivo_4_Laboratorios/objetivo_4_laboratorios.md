# Objetivo 4: Ejecución de los Laboratorios

## Descripción

Resolví los laboratorios prácticos de la plataforma Software Seguro: Imagen importante y Cotizaciones Dólar. Para cada uno armé un reporte con la plantilla del curso, con la evidencia del hallazgo y el cálculo de la criticidad con CVSS.

## Entregables

- Reporte: `objetivo_4_laboratorios.pdf`, generado con la plantilla del curso.

## Resumen

| Laboratorio | Hallazgo | Categoría (OWASP / CWE) | CVSS |
| --- | --- | --- | --- |
| Imagen importante | [Pendiente] | [Pendiente] | [Pendiente] |
| Cotizaciones Dólar | [Pendiente] | [Pendiente] | [Pendiente] |

---

## Laboratorio 1: Imagen importante

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de falla + dónde. Ej.: CSRF en el cambio de email / SSRF en el importador de imágenes] |
| **Categoría** | [OWASP + CWE. CSRF -> A01:2021 Broken Access Control / CWE-352. SSRF -> A10:2021 SSRF / CWE-918] |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación y por qué es explotable. Si es CSRF: qué acción se puede forzar y por qué no hay token ni SameSite. Si es SSRF: qué URL interna se puede alcanzar.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En CSRF suele ir UI:R (la víctima tiene que abrir la página del atacante). En SSRF suele ir S:C y C:H si se llega a datos internos.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```http
[Petición / PoC usada. Para CSRF, el formulario auto-enviable. Para SSRF, la URL interna probada.]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. CSRF: token anti-CSRF + SameSite. SSRF: validar la URL con lista blanca y bloquear direcciones internas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_imagen_importante_1.png)

---

## Laboratorio 2: Cotizaciones Dólar

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de falla + dónde. Ej.: CSRF en el cambio de email / SSRF en el importador de imágenes] |
| **Categoría** | [OWASP + CWE. CSRF -> A01:2021 Broken Access Control / CWE-352. SSRF -> A10:2021 SSRF / CWE-918] |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación y por qué es explotable. Si es CSRF: qué acción se puede forzar y por qué no hay token ni SameSite. Si es SSRF: qué URL interna se puede alcanzar.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En CSRF suele ir UI:R (la víctima tiene que abrir la página del atacante). En SSRF suele ir S:C y C:H si se llega a datos internos.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```http
[Petición / PoC usada. Para CSRF, el formulario auto-enviable. Para SSRF, la URL interna probada.]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. CSRF: token anti-CSRF + SameSite. SSRF: validar la URL con lista blanca y bloquear direcciones internas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_cotizaciones_dolar_1.png)

---
