# Objetivo 4: Ejecución de los Laboratorios

## Descripción

Resolví los laboratorios prácticos de inyección SQL de la plataforma Software Seguro: NSA, Home Banking, Galería de imágenes y Logs. Para cada uno armé un reporte con la plantilla del curso, con la evidencia del hallazgo y el cálculo de la criticidad con CVSS.

## Entregables

- Reporte: `objetivo_4_laboratorios.pdf`, generado con la plantilla del curso.

## Resumen

| Laboratorio | Hallazgo | Categoría (OWASP / CWE) | CVSS |
| --- | --- | --- | --- |
| NSA | [Pendiente] | [Pendiente] | [Pendiente] |
| Home Banking | [Pendiente] | [Pendiente] | [Pendiente] |
| Galería de imágenes | [Pendiente] | [Pendiente] | [Pendiente] |
| Logs | [Pendiente] | [Pendiente] | [Pendiente] |

---

## Laboratorio 1: NSA

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de inyección + dónde. Ej.: SQLi en el login] |
| **Categoría** | A03:2021 Injection / CWE-89: SQL Injection |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, qué control falta o falla y por qué eso es explotable. Qué tipo de SQLi es: in-band / UNION, basada en errores, o ciega (boolean/time).]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia, explicando por qué se eligió ese valor.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```sql
[Payload / inyeccion usada]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. Para SQLi, casi siempre: consultas parametrizadas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_nsa_1.png)

---

## Laboratorio 2: Home Banking

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de inyección + dónde. Ej.: SQLi en el login] |
| **Categoría** | A03:2021 Injection / CWE-89: SQL Injection |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, qué control falta o falla y por qué eso es explotable. Qué tipo de SQLi es: in-band / UNION, basada en errores, o ciega (boolean/time).]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia, explicando por qué se eligió ese valor.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```sql
[Payload / inyeccion usada]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. Para SQLi, casi siempre: consultas parametrizadas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_home_banking_1.png)

---

## Laboratorio 3: Galería de imágenes

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de inyección + dónde. Ej.: SQLi en el login] |
| **Categoría** | A03:2021 Injection / CWE-89: SQL Injection |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, qué control falta o falla y por qué eso es explotable. Qué tipo de SQLi es: in-band / UNION, basada en errores, o ciega (boolean/time).]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia, explicando por qué se eligió ese valor.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```sql
[Payload / inyeccion usada]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. Para SQLi, casi siempre: consultas parametrizadas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_galeria_de_imagenes_1.png)

---

## Laboratorio 4: Logs

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de inyección + dónde. Ej.: SQLi en el login] |
| **Categoría** | A03:2021 Injection / CWE-89: SQL Injection |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, qué control falta o falla y por qué eso es explotable. Qué tipo de SQLi es: in-band / UNION, basada en errores, o ciega (boolean/time).]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia, explicando por qué se eligió ese valor.]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```sql
[Payload / inyeccion usada]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer.]
**Resultado obtenido:** [Lo que la aplicacion hizo.]

### Recomendaciones

1. [Cambio que corrige la causa raiz. Para SQLi, casi siempre: consultas parametrizadas.]
2. [Medidas complementarias.]

**Verificación:** [Que repetir para confirmar que quedo corregido.]

### Evidencias

![Descripcion de la captura](./evidencia_logs_1.png)

---
