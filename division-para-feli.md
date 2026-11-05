# Cómo funciona la división (para explicarle a un chico de 7 años)

[TOC]

> Caso disparador: **60 ÷ 20**. La duda era si se pone el 3 arriba y un 0 abajo del 60. No: abajo del 60 va **60**, y el 0 aparece recién **después de restar**.

## 1. Primero la idea, después la cuenta

Una división se puede leer de dos formas. Para la cuenta escrita, la que mejor funciona es la segunda.

**Repartir:** "tengo 60 figuritas y las reparto entre 20 chicos, ¿cuántas le toca a cada uno?"

**Medir — esta es la clave:** "tengo 60 figuritas y armo bolsitas de 20, **¿cuántas bolsitas me salen?**"

Con la segunda forma, la pregunta que Feli se tiene que hacer en voz alta es siempre la misma:

> **¿Cuántas veces entra el 20 en el 60?**

Y eso se contesta con la tabla: 20, 40, 60. Tres veces.

**Dividir es la tabla de multiplicar leída al revés.** Si ya sabe multiplicar, ya sabe dividir: solo tiene que buscar el número que le falta.

## 2. Los nombres

Conviene que los sepa, porque sin la palabra *resto* la cuenta no se puede cerrar bien.

| Número | Cómo se llama | Qué significa |
|---|---|---|
| 60 | dividendo | lo que tengo |
| 20 | divisor | de a cuánto reparto |
| 3 | cociente | la respuesta, va arriba a la derecha |
| 0 | resto | lo que sobra porque ya no alcanza para una bolsita más |

Regla de oro: **el resto siempre tiene que ser menor que el divisor.** Si te sobra tanto como para armar otra bolsita, es que te quedaste corto con el cociente.

## 3. El mecanismo: cuatro pasos que se repiten

Esto es lo único que hay que memorizar, y sirve para cualquier división, por grande que sea.

```mermaid
flowchart TD
    A["1. PRUEBO: ¿cuántas veces entra el divisor? (sin pasarme)"] --> B["2. MULTIPLICO por el divisor y lo escribo ABAJO"]
    B --> C["3. RESTO"]
    C --> D{"¿Queda alguna cifra por bajar?"}
    D -->|"sí"| E["4. BAJO la cifra siguiente"]
    E --> A
    D -->|"no"| F["Listo: lo que quedó es el RESTO"]
```

En las cuentas chicas como 60 ÷ 20 el paso 4 nunca llega a usarse, porque no queda nada para bajar. Pero el **pruebo – multiplico – resto** está siempre.

## 4. El 60 ÷ 20 paso a paso

### Paso 1 — Pruebo

¿Cuántas veces entra el 20 en el 60? 20, 40, 60. Entra **3** veces.

El 3 va arriba, del lado del divisor.

```
   60 │ 20
      │────
      │  3
```

### Paso 2 — Multiplico y lo escribo abajo

3 × 20 = **60**. Ese 60 se escribe debajo del 60 de arriba.

Acá está el punto de la duda. Lo que se escribe abajo no es la respuesta ni un cero: es **lo que ya repartí**. Si armé 3 bolsitas de 20, usé 60 figuritas. Eso es lo que anoto.

```
   60 │ 20
 - 60 │────
      │  3
```

### Paso 3 — Resto

60 − 60 = **0**. Lo tenía todo, lo repartí todo, no me quedó nada.

```
   60 │ 20
 - 60 │────
 ─────│  3
    0 │
```

Y ahí sí **se cierra la cuenta**, porque el resto (0) ya es menor que el divisor (20): no alcanza para armar otra bolsita.

**Resultado:** 60 ÷ 20 = 3, resto 0. División exacta.

## 5. Por qué importa escribir el 60 y no el 0 directo

En esta cuenta los números cierran justos y el renglón de abajo parece un trámite inútil. Pero ese renglón es el motor de toda la división. Se ve apenas los números **no** cierran justo:

```
   70 │ 20
 - 60 │────
 ─────│  3
   10 │
```

¿Cuántas veces entra el 20 en el 70? Tres, porque con cuatro me paso (4 × 20 = 80). Escribo el **60**, resto, y me quedan **10**. Diez es menos que veinte, no alcanza para otra bolsita: **cociente 3, resto 10**.

Si en lugar del 60 hubiera escrito un 0, ese 10 no aparecería nunca.

> El renglón de abajo es el que te dice cuánto sobra. En 60 ÷ 20 sobra 0 **de casualidad**, no por regla.

## 6. La prueba de la cuenta

$$\text{cociente} \times \text{divisor} + \text{resto} = \text{dividendo}$$

- En la primera: $3 \times 20 + 0 = 60$ ✔️
- En la segunda: $3 \times 20 + 10 = 70$ ✔️

Es la forma de que se corrija sola, sin tener que preguntar si está bien.

## 7. Cómo contárselo con cosas que pueda tocar

Con 60 fideos, tapitas o porotos, lo que haya en la cocina.

- [ ] Que arme montoncitos de 20 hasta que no le alcance para otro
- [ ] Que cuente los montoncitos: **3**. Ése es el número que va arriba
- [ ] Que cuente lo que quedó suelto en la mesa: **nada**. Ése es el resto
- [ ] Recién ahí: "esto mismo es lo que estás escribiendo en la hoja"

La frase para repetir mientras escribe:

> **"Entra 3 veces → uso 60 → me quedan 0."**

Pruebo, multiplico, resto.

## 8. Un detalle para más adelante

60 ÷ 20 da lo mismo que 6 ÷ 2, porque se puede tachar un cero de cada lado.

Sirve buenísimo para verificar, pero **no conviene dárselo como método todavía**. Si aprende el atajo antes que el mecanismo, después se traba con 70 ÷ 20, donde el truco ya no sale redondo.
