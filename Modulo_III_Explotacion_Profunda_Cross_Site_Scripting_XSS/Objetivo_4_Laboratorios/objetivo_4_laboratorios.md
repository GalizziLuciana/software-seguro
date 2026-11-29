# Objetivo 4: Ejecución de los Laboratorios

## Descripción

Resolví los laboratorios prácticos de XSS de la plataforma Software Seguro: Búsqueda de usuarios, El blog de pepe, El blog de pepe securizado y Blog Hacklab. Para cada uno armé un reporte con la plantilla del curso, con la evidencia del hallazgo y el cálculo de la criticidad con CVSS.

## Entregables

- Reporte: `objetivo_4_laboratorios.pdf`, generado con la plantilla del curso.

## Resumen

| Laboratorio | Hallazgo | Tipo de XSS | CVSS |
| --- | --- | --- | --- |
| Búsqueda de usuarios | [Pendiente] | [Pendiente] | [Pendiente] |
| El blog de pepe | [Pendiente] | [Pendiente] | [Pendiente] |
| El blog de pepe securizado | [Pendiente] | [Pendiente] | [Pendiente] |
| Blog Hacklab | [Pendiente] | [Pendiente] | [Pendiente] |

---

## Laboratorio 1: Búsqueda de usuarios

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de XSS + dónde. Ej.: XSS reflejado en el buscador] |
| **Categoría** | A03:2021 Injection / CWE-79: Cross-site Scripting |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, dónde inserta el dato del usuario sin codificar y por qué es explotable. Qué tipo de XSS es: reflejado, almacenado o DOM.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En XSS reflejado suele haber UI:R (la víctima tiene que abrir el link) y S:C (el script corre en el navegador de la víctima).]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```html
[Payload XSS usado]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer: mostrar el texto sin ejecutarlo.]
**Resultado obtenido:** [Lo que la aplicacion hizo: ejecuto el script.]

### Recomendaciones

1. [Cambio que corrige la causa raiz: codificar la salida segun el contexto.]
2. [Medidas complementarias: CSP, usar textContent en vez de innerHTML, etc.]

**Verificación:** [Que repetir para confirmar que quedo corregido: el payload tiene que verse como texto.]

### Evidencias

![Descripcion de la captura](./evidencia_busqueda_de_usuarios_1.png)

---

## Laboratorio 2: El blog de pepe

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de XSS + dónde. Ej.: XSS reflejado en el buscador] |
| **Categoría** | A03:2021 Injection / CWE-79: Cross-site Scripting |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, dónde inserta el dato del usuario sin codificar y por qué es explotable. Qué tipo de XSS es: reflejado, almacenado o DOM.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En XSS reflejado suele haber UI:R (la víctima tiene que abrir el link) y S:C (el script corre en el navegador de la víctima).]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```html
[Payload XSS usado]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer: mostrar el texto sin ejecutarlo.]
**Resultado obtenido:** [Lo que la aplicacion hizo: ejecuto el script.]

### Recomendaciones

1. [Cambio que corrige la causa raiz: codificar la salida segun el contexto.]
2. [Medidas complementarias: CSP, usar textContent en vez de innerHTML, etc.]

**Verificación:** [Que repetir para confirmar que quedo corregido: el payload tiene que verse como texto.]

### Evidencias

![Descripcion de la captura](./evidencia_el_blog_de_pepe_1.png)

---

## Laboratorio 3: El blog de pepe securizado

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de XSS + dónde. Ej.: XSS reflejado en el buscador] |
| **Categoría** | A03:2021 Injection / CWE-79: Cross-site Scripting |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, dónde inserta el dato del usuario sin codificar y por qué es explotable. Qué tipo de XSS es: reflejado, almacenado o DOM.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En XSS reflejado suele haber UI:R (la víctima tiene que abrir el link) y S:C (el script corre en el navegador de la víctima).]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```html
[Payload XSS usado]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer: mostrar el texto sin ejecutarlo.]
**Resultado obtenido:** [Lo que la aplicacion hizo: ejecuto el script.]

### Recomendaciones

1. [Cambio que corrige la causa raiz: codificar la salida segun el contexto.]
2. [Medidas complementarias: CSP, usar textContent en vez de innerHTML, etc.]

**Verificación:** [Que repetir para confirmar que quedo corregido: el payload tiene que verse como texto.]

### Evidencias

![Descripcion de la captura](./evidencia_el_blog_de_pepe_securizado_1.png)

---

## Laboratorio 4: Blog Hacklab

### Hallazgo de Seguridad: [Nombre]

| Campo | Valor |
| --- | --- |
| **Nombre** | [Título corto: tipo de XSS + dónde. Ej.: XSS reflejado en el buscador] |
| **Categoría** | A03:2021 Injection / CWE-79: Cross-site Scripting |
| **Versión** | [Versión del software afectado, o N/A (No Aplica)] |
| **Vector CVSS** | [Score (Severidad) - `CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_`] |
| **URL afectada(s)** | [Una URL por línea, con método y parámetro] |

### Descripción

> Resumen ejecutivo. Para alguien que no es técnico, en 3 o 4 oraciones.

[Qué problema tiene el sistema, qué puede hacer un atacante, a quién perjudica y qué tan urgente es corregirlo.]

### Detalles de la vulnerabilidad

> Detalle técnico. Para el desarrollador que lo tiene que arreglar.

[Qué hace la aplicación, dónde inserta el dato del usuario sin codificar y por qué es explotable. Qué tipo de XSS es: reflejado, almacenado o DOM.]

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [_] | [_] | [_] | [_] | [_] | [_] | [_] | [_] |

- [Una línea por cada métrica que no sea obvia. En XSS reflejado suele haber UI:R (la víctima tiene que abrir el link) y S:C (el script corre en el navegador de la víctima).]

### Cómo se detectó

> Prueba de Concepto. Cualquiera tiene que poder repetirla siguiendo los pasos.

**Requisitos:** [Herramientas, cuentas o datos que hacen falta.]

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

```html
[Payload XSS usado]
```

**Resultado esperado:** [Lo que la aplicacion deberia hacer: mostrar el texto sin ejecutarlo.]
**Resultado obtenido:** [Lo que la aplicacion hizo: ejecuto el script.]

### Recomendaciones

1. [Cambio que corrige la causa raiz: codificar la salida segun el contexto.]
2. [Medidas complementarias: CSP, usar textContent en vez de innerHTML, etc.]

**Verificación:** [Que repetir para confirmar que quedo corregido: el payload tiene que verse como texto.]

### Evidencias

![Descripcion de la captura](./evidencia_blog_hacklab_1.png)

---
