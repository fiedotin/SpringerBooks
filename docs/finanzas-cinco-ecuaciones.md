# Las cinco ecuaciones, el endowment de Harvard y qué hay de cierto en el hilo de @Ryomenex

**Qué es esto:** una verificación, punto por punto, de un hilo de X del 5/8/2026 sobre el fondo
patrimonial (*endowment*) de Harvard y la matemática de armar una cartera, más la explicación
de las cinco ecuaciones que el hilo menciona.

**Qué NO es esto:** asesoramiento de inversión. No hay acá ninguna recomendación de instrumentos,
carteras ni asignaciones. Todo lo que sigue es explicación de conceptos y verificación de datos.
Si alguna decisión concreta depende de esto, corresponde hablarlo con un asesor matriculado que
conozca tu situación.

**Cómo está armado:** cada afirmación del hilo tiene un veredicto y una fuente. Lo que no pude
verificar está en la sección 7, dicho explícitamente. Ningún número entró acá sin fuente.

---

## 1. Veredicto en una tabla

| # | Afirmación del hilo | Veredicto |
|---|---|---|
| 1 | Harvard necesita 8% de retorno (5% de gasto + 3% de inflación) | **Correcto en la lógica, exagerado en el "todos los años"** |
| 2 | Si no llegás a ese número, las obras paran y los profesores se van | **Falso** — el gasto está suavizado, no se corta por un mal año |
| 3 | El 40% del presupuesto operativo sale del endowment | **Correcto redondeando** — la cifra oficial es 37% de los ingresos |
| 4 | "No de matrículas. No de subsidios." | **Falso** — matrículas + investigación aportan otro 37% |
| 5 | Jake Xia maneja los mercados públicos de ese fondo | **Casi correcto** — es Managing Director de HMC; dirigió una cartera *beta* de mercados públicos, no todos los mercados públicos |
| 6 | Enseña la matemática gratis en el MIT | **Correcto y verificado** |
| 7 | "Uno de los cinco cursos más vistos de OpenCourseWare" | **Confunde clase con curso** — una *clase* suya es top 5 de videos, el curso no figura como top 5 |
| 8 | El ejercicio de la hoja en blanco (Apple, monedas raras) | **Correcto y verificado palabra por palabra** |
| 9 | "Sin reglas" | **Falso** — Xia pide explícitamente repartir el 100% |
| 10 | "Ni un alumno hace la pregunta que importa" | **Falso** — el primer alumno que habla pregunta exactamente eso |
| 11 | La respuesta ganó el Nobel, se llama frontera eficiente | **Correcto** (Markowitz, 1990) |
| 12 | Xia la dibuja en el pizarrón en menos de un minuto | **Adorno** — el pizarrón sí, el minuto no |
| 13 | Las cinco ecuaciones entran en una servilleta y son gratis | **Correcto** |
| 14 | Bono al 5% con inflación del 4% = 1% real | **Correcto como idea, mal la cuenta** — es 0,96%, y la diferencia se agranda con inflación alta |
| 15 | "Dimensionar es el trabajo entero" | **Exagerado** — importa mucho más de lo que se cree, pero no es "el trabajo entero", y el propio Xia dice lo contrario |

---

## 2. Los datos duros, uno por uno

### 2.1 "Harvard necesita 8% de retorno todos los años sólo para mantener las luces prendidas"

La lógica es correcta y sale del propio informe de Harvard. El *Financial Overview* del año
fiscal 2025 (cerrado el 30/6/2025) dice textualmente:

> "Generally, the annual endowment payout is 5% of its market value, though the actual payout
> rate can vary each year based on endowment returns."

Y sobre la inflación:

> "The University's endowment spending practices balance two competing goals: the need to
> provide a stable and sufficient distribution to fund the operating budget, and the obligation
> both legally and to our donors to maintain the long-term value of the endowment in order to
> preserve its future purchasing power."

Es decir: gastás 5% y necesitás reponer la inflación para que el fondo valga lo mismo en poder
adquisitivo dentro de veinte años. Si la inflación es 3%, necesitás cerca de 8%. *Harvard
Magazine*, cubriendo el mismo informe, lo describe como equilibrar "a 5 percent annual
distribution rate and annual inflation of 3 percent or so".

**Dos correcciones.**

**Primera, la cuenta exacta no es 8%, es 8,15%.** Los porcentajes no se suman, se multiplican:

```
1,05 × 1,03 − 1 = 0,0815  →  8,15%
```

Chiquito, pero es el mismo error que aparece después en la ecuación del retorno real, y ahí sí
importa.

**Segunda, y esta es grande: no es "todos los años".** Acá el hilo se va al pasto. El fondo no
se gasta según lo que rindió el año pasado. La distribución se calcula sobre un promedio móvil
del valor de mercado, precisamente para que un mal año no vacíe las aulas. La prueba está en la
serie de *payout rate* que publica Harvard para 2007–2025: va de 4,2% a 6,1%. Fijate lo que pasó
en 2009, el año del derrumbe: la tasa de payout **subió**, porque el denominador (el valor del
fondo) se desplomó y el gasto se mantuvo. Exactamente lo contrario de "las obras paran".

Y el remate: en el año fiscal 2025 el endowment rindió **11,9%**, muy por encima del 8%. Harvard
igual cerró con **déficit operativo de USD 113 millones**. O sea que el 8% ni garantiza que no
haya déficit ni es un umbral de supervivencia anual. Es un promedio de largo plazo.

Datos duros del año fiscal 2025, del informe oficial:

| Concepto | Cifra |
|---|---|
| Valor del endowment al 30/6/2025 | USD 56.930 millones |
| Retorno del año fiscal 2025 | 11,9% (9,6% en 2024) |
| Distribución para operaciones | USD 2.500 millones |
| Ingresos operativos totales | USD 6.700 millones |
| Gastos operativos totales | USD 6.800 millones |
| Déficit operativo | USD 113 millones (−1,7%) |

### 2.2 "El 40% del presupuesto operativo sale de una sola cartera. No de matrículas. No de subsidios."

**La primera mitad es correcta redondeando hacia arriba.** El número oficial es 37% de los
*ingresos*: USD 2.500 millones sobre USD 6.700 millones. El propio informe usa las dos
formulaciones — en el cuerpo dice "37% of Harvard's total operating revenue", y en la carta del
Tesorero dice "nearly 40% of the University's operations". Contra los gastos de USD 6.800
millones da 36,8%. Así que el 40% del hilo es defendible, pero la cifra precisa es 37%.

**La segunda mitad es falsa.** Este es el desglose oficial de ingresos del año fiscal 2025:

| Fuente | % de ingresos |
|---|---|
| Distribución del endowment | 37% |
| Matrículas y otros ingresos estudiantiles | 22% |
| Investigación patrocinada (federal + no federal) | 15% |
| Donaciones de uso corriente | 9% |
| Otros | 17% |

Matrículas (22%) más investigación patrocinada (15%) suman **37%** — exactamente lo mismo que el
endowment. Decir "no de matrículas, no de subsidios" es directamente incorrecto: esas dos fuentes
juntas aportan tanto como el fondo. Lo cierto es que el endowment es la **fuente individual más
grande**, no la única ni la mayoritaria.

En números: investigación federal USD 629 millones en 2025 (una caída del 8% tras la suspensión
de subsidios), no federal USD 345 millones (+6%), donaciones de uso corriente USD 629 millones
(récord histórico). Sí, los dos USD 629 millones son coincidencia; están confirmados por fuentes
separadas.

### 2.3 Jake Xia

**Confirmado:** existe, y la ficha oficial del curso 18.642 (otoño 2024) del MIT OpenCourseWare
lo lista como "research affiliate in the MIT Department of Mathematics" y "managing director of
Harvard Management Company".

**Su historia:** llegó a HMC en 2013 desde Morgan Stanley, donde estuvo 17 años (llegó a jefe de
*Global Structured Rates Trading* en Nueva York). Entró a HMC como **Chief Risk Officer**. Tiene
un doctorado en ingeniería eléctrica y ciencias de la computación del MIT.

**Dónde el hilo se estira:** "maneja los mercados públicos de ese fondo" sugiere que dirige toda
la inversión en mercados públicos de Harvard. Lo que pude documentar es más acotado: HMC armó un
equipo interno para una *cartera beta de mercados públicos* — ETFs y estrategias que replican
índices a bajo costo — y ese equipo quedó a cargo de Xia. Es una parte de los mercados públicos,
no el conjunto. Su título actual verificable es Managing Director.

Detalle no menor que confirma el vínculo: en la clase, Xia interrumpe cuando entran unas personas
y aclara "actually, these are my colleagues from Harvard Management".

### 2.4 "Uno de los cinco cursos más vistos de OpenCourseWare. Millones de vistas."

Acá hay una confusión de categorías que conviene marcar.

Lo que es cierto: MIT Open Learning publicó en agosto de 2022 la lista de los **cinco videos más
vistos de todos los tiempos** del canal de YouTube de OCW, y el puesto 3 es "Financial Terms and
Concepts" — la Clase 1 de 18.S096, dictada por Kempthorne, Lee, Strela y Xia. Los cinco videos
juntos acumulaban **41,5 millones de vistas** a esa fecha.

Lo que no es cierto: eso es un ranking de **clases sueltas**, no de **cursos**. El hilo dice
"cursos". OCW mantiene por separado una página de "Most Popular Courses" que, según su propio
texto, lista "the 20 most visited courses on OCW over the past month" — un ranking mensual, no
histórico. No pude extraer esa lista (la página se arma con JavaScript), así que no puedo afirmar
ni negar que el curso figure ahí hoy.

Sobre las "millones de vistas": es plausible dado el ranking, pero **no lo pude verificar**.
YouTube bloqueó el acceso automatizado y no conseguí el contador individual del video.

### 2.5 La hoja en blanco

Esto es lo mejor verificado de todo el hilo, y es el punto donde el hilo se traiciona a sí mismo.

La transcripción oficial de la Clase 16 (Portfolio Management, dictada por Xia) está publicada
por el MIT. Textual:

> "You wondered why I handed out to each of you a page. So does everyone have a blank page by
> now? [...] So I want every one of you to use that blank page to construct a portfolio, OK?
> [...] So what I want you to do is to write down, to break down the 100% of what do you want to
> have in your portfolio. OK, you said, give me choices. No, I'm not going to give you choices.
> [...] but I want you to do it in five minutes."

Y las respuestas que lee en voz alta:

> "small cap equities, bonds, real estate, commodities [...] government bonds, top hedge funds.
> So natural resources, timber land, farmland, checking account, stocks, cash, corporate bonds,
> **rare coins, lotteries**, collectibles. That's very unique. And **Apple's stock**, Google
> stock, gold, long term saving annuities."

Las monedas raras y las acciones de Apple del hilo son reales. Bien ahí.

**Pero hay dos cosas que el hilo dice y la transcripción desmiente.**

**Una: "sin reglas" es falso.** Xia pide explícitamente *"break down the 100%"*. O sea, la
consigna **es** repartir porcentajes. No es que los alumnos se olvidaron de dimensionar por
distraídos; se les pidió que dimensionaran.

**Dos: "ni un alumno hace la única pregunta que importa" es falso.** Xia pregunta qué dudas les
surgieron, y el primer alumno que levanta la mano dice, textual:

> "AUDIENCE: [INAUDIBLE] how do I know what's the right balance to draw in my portfolio? Whether
> it would be cash, bills, or stuff like that?"

Esa **es** la pregunta del tamaño de posición. El hilo construye su golpe de efecto sobre un
alumno que, en la grabación, pregunta exactamente lo que el hilo asegura que nadie pregunta.

**Sobre el minuto en el pizarrón:** que Xia usa el pizarrón es cierto y él lo explicita ("that's
the only slide I'm going to use today [...] I'm going to write down everything"). Pero la frontera
eficiente no aparece en un minuto: la construye a lo largo de buena parte de la clase encadenando
casos especiales de dos activos, y encima aclara que el tema ya había sido dado por Peter
Kempthorne en una clase anterior. El "menos de un minuto" es adorno.

---

## 3. Las dos objeciones de las respuestas

### 3.1 @carsonrcole: "USD 190.000 por alumno, ¿adónde va esa plata?"

**La aritmética le da.** USD 56.900 millones × 8% = USD 4.552 millones. Dividido 24.000 alumnos
= USD 189.667. Y la matrícula de alumnos también le da: Harvard reportó **24.317** estudiantes en
otoño de 2025 (20.613 de carrera + 3.704 de Extension).

**Pero la cuenta mide algo que no existe.** Tres problemas:

**Uno: ese 8% nunca se gasta.** El 8% es lo que el fondo tiene que *ganar*; lo que se *reparte*
es el 5%. Los otros tres puntos se quedan adentro reponiendo la inflación. La plata que
efectivamente salió del fondo en 2025 fueron USD 2.500 millones, no USD 4.552 millones. Por
alumno: **USD 102.809**, no USD 190.000. La objeción infla la cifra un 85%.

**Dos: el 80% de esa plata no se puede mover.** El informe oficial es explícito:

> "more than 80% of its market value is legally restricted under the terms of donor agreements"

El endowment son **14.765 fondos separados**, cada uno con un destino escrito por su donante:
una cátedra específica, becas de una escuela específica, la conservación de un museo. Harvard no
puede juntar todo y repartirlo per cápita. El informe dedica un párrafo entero a desarmar
justamente esta idea: *"There is a common misconception that endowments, including Harvard's, can
be easily accessed like checking accounts, available for any purpose at any time as long as funds
exist."*

**Tres: la plata está publicada.** Harvard informa cómo se reparte la distribución anual:

| Destino | % de la distribución |
|---|---|
| Cátedras (professorships) | 22% |
| Becas y apoyo estudiantil | 19% |
| Apoyo general a la misión | 18% |
| Designado por escuela/unidad | 14% |
| Otros | 11% |
| Investigación | 6% |
| Apoyo a programas | 5% |
| Bibliotecas y museos | 3% |
| Docencia y profesorado | 2% |

Y el destino concreto más visible: más de **USD 750 millones** en ayuda financiera, con las
familias de menos de USD 100.000 de ingresos anuales pagando cero y las de menos de USD 200.000
sin pagar matrícula.

**Veredicto:** la pregunta es legítima y está bien hecha — es mucha plata. La cuenta que la
acompaña está inflada al doble y sugiere una discrecionalidad que no existe. Y la respuesta al
"¿adónde va?" es pública desde hace años.

### 3.2 @ArchivistHQ: "no lo necesita, porque entran donaciones constantemente"

**En principio tiene razón; en magnitud, no llega.** Las donaciones existen y son grandes, pero
hay que separarlas:

- **Donaciones al endowment** (que agrandan el fondo): **USD 400 millones** en 2025. Eso es el
  **0,70%** del fondo de USD 56.930 millones. Contra los USD 4.552 millones que representa el
  requisito del 8%, cubre el **8,8%**. Es decir: las donaciones aportan menos de una décima parte
  de lo que el hilo dice que hace falta.
- **Donaciones de uso corriente** (que se gastan ya, no engrosan el fondo): USD 629 millones,
  récord histórico, el 9% de los ingresos. Esta plata sí alivia el presupuesto operativo — pero
  no reduce en nada el requisito de retorno del fondo, porque no entra al fondo.

Además, la mayoría de la plata nueva llega **con restricciones nuevas y obligaciones de gasto
nuevas**: una cátedra donada obliga a pagar un sueldo de cátedra para siempre. No es capital
libre que reduzca la presión; muchas veces la aumenta.

**Veredicto:** la objeción apunta a algo real (el hilo ignora las donaciones) pero se queda corta
por un orden de magnitud. La objeción *buena* al hilo es otra, y es la que expliqué en 2.1: el
8% no es un umbral anual de supervivencia porque el gasto está suavizado.

---

## 4. Las cinco ecuaciones

Las cinco entran en una servilleta y ninguna está detrás de un paywall. Eso el hilo lo tiene
bien. Vamos una por una: la fórmula, un ejemplo con números, para qué sirve, y dónde te engaña.

### 4.1 Crecimiento compuesto

```
VF = VP × (1 + r)^n

VF = valor final    VP = valor presente    r = tasa por período    n = cantidad de períodos
```

**Ejemplo.** USD 10.000 al 8% anual durante 30 años:

```
10.000 × 1,08^30 = 100.627
```

Diez veces la plata. Ahora bajá la tasa de 8% a 5%:

```
10.000 × 1,05^30 = 43.219
```

Tres puntos de tasa se comieron el 57% del resultado final. **Ese es el punto de la ecuación:**
en horizontes largos, diferencias chicas de tasa producen diferencias enormes de resultado. Por
eso las comisiones anuales del 1,5% importan tanto más de lo que parecen — no te sacan 1,5%, te
sacan un pedazo del exponente.

**Dónde engaña.** Tres trampas:

1. **La `r` tiene que ser la tasa que efectivamente lograste, no el promedio publicado.** Esto es
   la sección 4.3 y es la trampa más común de todas.
2. **Asume que reinvertís todo y no sacás nada.** Si retirás plata, o pagás impuestos en el
   camino, o hay comisiones, el exponente trabaja sobre menos capital cada año.
3. **Es nominal.** Esos USD 100.627 de dentro de 30 años no compran lo que compran hoy. Para
   saber qué compran, aplicá la ecuación 4.5.

### 4.2 Valor presente

Es la de arriba dada vuelta: ¿cuánto vale hoy una plata que voy a cobrar después?

```
VP = VF / (1 + r)^n
```

**Ejemplo.** USD 1.000 dentro de 10 años, descontados al 8%:

```
1.000 / 1,08^10 = 463,19
```

Al 12%:

```
1.000 / 1,12^10 = 321,97
```

**Para qué sirve.** Es la ecuación que hay detrás de valuar cualquier cosa que produzca un flujo
en el tiempo: un bono, un alquiler, un negocio. Es literalmente cómo se valúa una propiedad de
renta por el método de ingresos.

**Dónde engaña — y esta es la trampa fuerte.** La `r` que ponés como tasa de descuento no es un
dato, es **una opinión tuya**. Y el resultado es hipersensible a esa opinión: pasar de 8% a 12%
recortó el valor un 30% sin que cambiara un solo peso del flujo. Cualquiera que te muestre una
valuación por flujo descontado está mostrándote, en el fondo, su tasa de descuento. Preguntá
siempre cuál usó y por qué. Y ojo con el otro lado: el flujo futuro que ponés en el numerador
también es un pronóstico, no un hecho. Dos supuestos discutibles, un resultado con dos decimales
que parece exacto.

### 4.3 Media geométrica vs. media aritmética

Esta es la que más gente lee mal, así que va con más detalle.

```
Media aritmética:  (r₁ + r₂ + ... + rₙ) / n

Media geométrica:  [(1+r₁)(1+r₂)...(1+rₙ)]^(1/n) − 1
```

**El ejemplo mínimo.** Un activo sube 100% un año y baja 50% al siguiente.

- Media aritmética: (+100% − 50%) / 2 = **+25% por año**
- Media geométrica: √(2,00 × 0,50) − 1 = **0% por año**

¿Cuál es la verdad? Poné números: empezás con 100, subís a 200, bajás 50% y volvés a 100.
**Terminaste igual que como empezaste.** El "+25% anual" es una media aritmética perfectamente
bien calculada que describe una ganancia que no existió.

**Un caso más realista.** Un fondo con estos cinco años:

| Año | Retorno |
|---|---|
| 1 | +60% |
| 2 | −40% |
| 3 | +30% |
| 4 | −20% |
| 5 | +25% |

- Media aritmética: **+11,0% anual**
- Media geométrica: **+4,53% anual**
- Acumulado real en 5 años: **+24,8%**

El folleto puede decir, sin mentir técnicamente, "retorno promedio anual del 11%". Lo que vos
cobraste fue 4,53% anual. La diferencia son 6,5 puntos por año, y es toda de la volatilidad.

**La regla general.** La brecha entre las dos medias se aproxima bien por:

```
media geométrica ≈ media aritmética − (volatilidad² / 2)
```

Con una media aritmética del 15% y una volatilidad del 30%:

```
0,15 − (0,30² / 2) = 0,15 − 0,045 = 10,5%
```

Cuatro puntos y medio que desaparecen. Esto se llama **arrastre de volatilidad** (*volatility
drag*), y tiene una consecuencia que no es obvia: entre dos inversiones con la misma media
aritmética, **la más volátil termina con menos plata**. La volatilidad no es sólo incomodidad
psicológica; te cuesta retorno realizado.

**Dónde engaña.** La media aritmética siempre es mayor o igual que la geométrica (son iguales
sólo si todos los retornos son idénticos). Y cuanto más volátil la serie, más grande la brecha.
Entonces: **cuanto peor se portó una inversión, más favorecida queda al reportarla con media
aritmética.** No hace falta suponer mala fe para que el sesgo esté ahí. Cuando veas "retorno
promedio anual", la pregunta es una sola: *¿promedio de cuál?* Si no lo aclara, asumí que es el
aritmético y hacé la cuenta vos.

Xia da su propia versión de esto en la clase, y es más linda porque muestra el lado bueno:

> Activo A: sube 100% el año 1, baja 50% el año 2 → termina en 100.
> Activo B: baja 50% el año 1, sube 100% el año 2 → termina en 100.
> **Cada uno por separado no ganó nada.**

Ahora poné 50% y 50%, **rebalanceando al final de cada año**:

```
Año 1:  0,50 × 2,00 + 0,50 × 0,50 = 1,25        (+25%)
        rebalanceo a 50/50
Año 2:  1,25 × (0,50 × 0,50 + 0,50 × 2,00) = 1,5625   (+25%)
```

+25% anual sin un solo año negativo, combinando dos activos que por separado no dieron nada. Sin
rebalancear, la misma cartera termina en 1,00 — o sea, en nada. **Todo el rendimiento vino del
rebalanceo**, no de los activos.

Ahora, la advertencia que hay que poner y el hilo no pone: este ejemplo está construido para que
funcione. Correlación perfectamente negativa, reversión perfecta, sin costos de transacción, sin
impuestos por realizar ganancias. En el mundo real ninguna de las cuatro cosas se cumple. Sirve
para entender el mecanismo, no como promesa de resultado.

### 4.4 La regla del 72

```
años para duplicar ≈ 72 / tasa en %
```

**Ejemplo.** Al 8%: 72 / 8 = **9 años**. El cálculo exacto (ln 2 / ln 1,08) da **9,01 años**.
Casi perfecto.

**Para qué sirve.** Para hacer la cuenta en la cabeza mientras alguien te habla, sin calculadora.
Ese es todo su valor, y es real.

**Dónde engaña.** Es una aproximación, y sólo es buena en un rango:

| Tasa | Regla del 72 | Exacto | Error |
|---|---|---|---|
| 2% | 36,0 años | 35,00 | +2,9% |
| 4% | 18,0 | 17,67 | +1,9% |
| 6% | 12,0 | 11,90 | +0,8% |
| **8%** | **9,0** | **9,01** | **−0,1%** |
| 10% | 7,2 | 7,27 | −1,0% |
| 15% | 4,8 | 4,96 | −3,2% |
| 20% | 3,6 | 3,80 | −5,3% |

Anda bien entre 4% y 12%, más o menos. Fuera de ahí se degrada. **Con tasas argentinas es
directamente inútil** — a inflación de tres dígitos la regla no significa nada.

Y la trampa que importa más que la precisión: **la regla te dice cuánto tarda en duplicarse el
número nominal.** Si tenés 8% nominal con 5% de inflación, tu plata nominal se duplica en 9 años
pero tu *poder de compra* se duplica en 24 (72 dividido el 3% real). Si querés saber cuándo
podés comprar el doble de cosas, aplicá la regla sobre la tasa **real** — la de la ecuación
siguiente.

### 4.5 Retorno real

```
retorno real = (1 + nominal) / (1 + inflación) − 1
```

La versión que usa casi todo el mundo es restar: `real ≈ nominal − inflación`. Sirve con números
chicos y falla feo con números grandes.

**Ejemplo del hilo.** Bono "garantizado al 5%", inflación 4%:

```
1,05 / 1,04 − 1 = 0,96%
```

El hilo dice 1%. La cuenta correcta da **0,96%**. La diferencia es despreciable acá — pero mirá
qué pasa cuando los números se agrandan:

| Nominal | Inflación | Restando (mal) | Fórmula (bien) |
|---|---|---|---|
| 5% | 4% | 1,00% | **0,96%** |
| 40% | 30% | 10,00% | **7,69%** |

Con inflación del 30%, la resta te sobreestima el retorno real en 2,3 puntos, un 30% de error
sobre el número que importa. **En Argentina la resta no sirve.** Usá la división.

**Dónde engaña, más allá de la aritmética.** Tres cosas:

1. **Los impuestos salen del número nominal, no del real.** Si ganás 40% nominal con 30% de
   inflación y pagás impuesto sobre el 40%, podés terminar con retorno real negativo habiendo
   pagado impuesto a una "ganancia" que nunca existió.
2. **¿Qué inflación?** El índice oficial mide una canasta promedio. Si tu gasto real no se parece
   a esa canasta, tu inflación personal es otra. El número que te importa a vos no está publicado.
3. **¿Qué moneda?** Un retorno en dólares deflactado por inflación argentina y uno deflactado por
   inflación estadounidense son dos números distintos que miden cosas distintas. Hay que decir
   cuál se está usando.

**Sobre el remate del hilo** — *"la industria no lo esconde, sólo espera que nunca hagas la cuenta
vos mismo"* — eso es una afirmación sobre intenciones y no es verificable. Lo que sí es
verificable y suficiente: los retornos se publican casi siempre en nominal, la cuenta para pasar
a real es una división, y nadie la hace por vos.

---

## 5. La frontera eficiente y el tamaño de posición

### 5.1 La idea, sin jerga

Cuando combinás dos inversiones, el **retorno** de la mezcla es el promedio ponderado de los
retornos. Eso es obvio: 50% de algo que da 8% y 50% de algo que da 4% da 6%.

Lo que **no** es obvio: el **riesgo** de la mezcla **no** es el promedio ponderado de los riesgos.
Casi siempre es menor. Cuánto menor depende de la **correlación**: qué tanto se mueven juntas las
dos cosas.

De ahí sale todo. Si el retorno se promedia pero el riesgo se hunde, entonces existen
combinaciones que te dan más retorno con el mismo riesgo, o el mismo retorno con menos riesgo,
que cualquiera de las dos piezas por separado. La **frontera eficiente** es el borde de lo
posible: el conjunto de mezclas donde ya no podés mejorar el retorno sin aceptar más riesgo.
Todo lo que quede adentro de ese borde es una cartera que podés mejorar gratis.

Xia lo define así en la clase:

> "It's really the possible combinations of those investments you can push out to the boundary
> that you can no longer find another combination — given the same standard deviation, you can no
> longer find a higher return."

Eso ganó el **Premio en Ciencias Económicas 1990**, otorgado a Harry Markowitz, Merton Miller y
William Sharpe "for their pioneering work in the theory of financial economics"; a Markowitz
específicamente "for having developed the theory of portfolio choice". El hilo tiene razón.

### 5.2 Un ejemplo con números

Dos activos:

- **A**: retorno esperado 8%, volatilidad 18%
- **B**: retorno esperado 4%, volatilidad 6%
- Correlación entre ellos: **0**

A ojo, B parece "el conservador" y A "el agresivo". Ahora mirá:

| Mezcla | Retorno | Volatilidad |
|---|---|---|
| 100% B | 4,00% | 6,00% |
| 10% A / 90% B | **4,40%** | **5,69%** |
| 20% A / 80% B | **4,80%** | 6,00% |
| 100% A | 8,00% | 18,00% |

Leelo despacio, porque el resultado es contraintuitivo:

- **10% A / 90% B te da más retorno Y menos riesgo que 100% B.** Meterle una pizca del activo
  "peligroso" a la cartera "segura" la hizo más segura. No es magia: es que A y B no se mueven
  juntos, entonces los movimientos de A se cancelan parcialmente contra los de B.
- **20% A / 80% B te da exactamente el mismo riesgo que 100% B (6,00%) con 0,8 puntos más de
  retorno anual.**

Conclusión: **100% B no está en la frontera eficiente.** Es una cartera dominada — hay
alternativas estrictamente mejores. Y el que la eligió no eligió mal *qué* comprar; eligió mal
*cuánto*. Ese es exactamente el punto que el hilo quiere hacer, y con estos números se sostiene.

Es también lo que Xia llama "the closest thing in investment to a free lunch is diversification" —
aclarando enseguida, cuando un alumno se lo repite al final de la clase: *"Diversification is a
free lunch, yes. **Not so free, right, in the end.** It's free to a certain extent."*

### 5.3 Los supuestos, que es donde vive el problema

Para calcular ese cuadrito necesité tres números por activo: retorno esperado, volatilidad y
correlación. **Ninguno de los tres es observable.** Son pronósticos. La frontera eficiente es una
máquina que convierte pronósticos en pesos de cartera, y la calidad de la salida no puede ser
mejor que la de la entrada.

Los supuestos completos:

1. **Conocés μ, σ y ρ de antemano.** No los conocés. Los estimás con datos del pasado.
2. **El riesgo es la varianza.** Esto asume que los retornos se distribuyen más o menos normal.
   No lo hacen.
3. **Los parámetros son estables.** No lo son.
4. **Un solo período.** No hay costos de transacción, ni impuestos por rebalancear, ni problemas
   de liquidez.

Xia lo dice sin vueltas en la clase:

> "You're trying to forecast volatility, forecast return, forecast correlation, all based on
> historical data. It's like [...] driving by looking at the rear view mirror. That's the only
> thing you look at, right? You don't know what's going on, happening in front of you."

### 5.4 Las tres críticas conocidas

**(a) Sensibilidad a los parámetros: el "maximizador de errores".**

Richard Michaud lo bautizó en 1989 en el *Financial Analysts Journal*: la optimización
media-varianza tiende a **maximizar el impacto de los errores de estimación**. La lógica es
perversa: el optimizador busca el activo que se ve mejor en los datos, y el que se ve mejor en
los datos suele ser el que tiene el error de estimación más favorable. El optimizador no busca
los mejores activos, busca los errores más grandes.

Con dos activos no correlacionados el efecto es suave: cambiar el retorno esperado de A del 8% al
9% mueve su peso del 25% al 28%. Molesto, no dramático.

Con activos **correlacionados** se descontrola. Ejemplo con tres activos, donde A y B son casi
gemelos (correlación 0,95) y ambos rinden 8% esperado:

| Supuesto sobre A | Peso de A | Peso de B | Peso de C |
|---|---|---|---|
| A rinde 8,0% (= B) | 17,6% | 17,6% | 64,8% |
| A rinde 8,5% | 51,0% | **−14,3%** | 63,3% |
| A rinde 9,0% | 83,8% | **−45,7%** | 61,9% |

Media décima de punto de diferencia en un pronóstico —una diferencia que **nadie puede estimar
con esa precisión**— y el optimizador pasa de repartir en partes iguales a irse largo 51% en uno
y **vender en corto** al otro. El resultado no refleja información; refleja ruido amplificado.

**(b) La evidencia de que ni siquiera gana.**

DeMiguel, Garlappi y Uppal publicaron en 2009 en *The Review of Financial Studies* la prueba más
incómoda: compararon 14 modelos de optimización contra la regla más tonta posible —**1/N**, o sea
partes iguales entre todo— sobre siete conjuntos de datos. Resultado: ninguno de los 14 le ganó
consistentemente al 1/N en ratio de Sharpe, retorno equivalente cierto ni rotación. Su conclusión:
fuera de muestra, la ganancia de la diversificación óptima queda más que compensada por el error
de estimación.

O sea: el aparato que ganó el Nobel, aplicado con datos reales, no le gana a repartir en partes
iguales. Eso no invalida la teoría — invalida la idea de que la teoría se aplica apretando un
botón.

**(c) Las correlaciones se van a 1 justo cuando las necesitás.**

Toda la ventaja de la diversificación viene de que las cosas no se mueven juntas. El problema
documentado es que **se mueven juntas precisamente en las crisis**. Longin y Solnik lo midieron
en el *Journal of Finance* (2001) usando teoría de valores extremos sobre mercados accionarios
internacionales, y encontraron que la correlación aumenta en los períodos bajistas de retornos
extremos — no simplemente en los períodos volátiles, sino específicamente en las caídas grandes.

La diversificación funciona en el 95% de los días, que es cuando no la necesitás, y se desarma en
el 5% restante, que es cuando importa. La correlación que usaste para calcular tu frontera se
midió mayormente sobre el 95% tranquilo.

Xia agrega en clase una razón estructural para esto, que un alumno le formula y él aprueba:

> "If you're looking for this stationary best way of optimizing your portfolio, chances are
> everybody else is going to figure out the same thing. And eventually, you end up in the
> situation and you actually get killed."

Si todos corren el mismo optimizador con los mismos datos, todos terminan con la misma cartera y
todos venden lo mismo el mismo día. La optimización individual desoptimiza el sistema. Es un
problema que ninguna cantidad de matemática mejor resuelve, porque no es un problema de
matemática.

**(d) Bonus: la paridad de riesgo tampoco lo arregla.**

La clase de Xia dedica un bloque a *risk parity* — repartir por riesgo en vez de por valor de
mercado, término acuñado por Edward Qian en 2005 — como la alternativa elegante al clásico 60/40.
Su conclusión, después de discutir tanto 2008 (donde funcionó) como mayo–junio de 2013 (donde
falló feo al subir las tasas): *"risk parity appears to be another elegant way of proposing the
optimal strategy but it has the same problems."* Los mismos pronósticos, los mismos errores.

Y un matiz técnico útil que aportó un alumno y Xia validó: **los retornos esperados no se pueden
estimar bien ni con más datos; las volatilidades sí mejoran con más datos.** Por eso los métodos
que dependen sólo de volatilidad son un poco más robustos que los que dependen de retornos
esperados. Un poco.

---

## 6. ¿Es cierto que dimensionar importa más que elegir qué comprar?

Esta es la tesis de fondo del hilo. La respuesta corta: **importa muchísimo más de lo que la
gente cree, y bastante menos que "el trabajo entero".**

### 6.1 De dónde sale la idea

En 1986, Brinson, Hood y Beebower publicaron "Determinants of Portfolio Performance" y
encontraron que **el 93,6% de la variabilidad de los retornos en el tiempo** de los fondos de
pensión que estudiaron se explicaba por la política de asignación de activos, dejando a la
selección de títulos y al *market timing* papeles menores.

Ese 93,6% se convirtió en el "90% de tus retornos vienen de la asignación de activos" que circula
por todos lados. **Y es una tergiversación.**

### 6.2 La corrección que casi nadie cita

En 2000, Ibbotson y Kaplan publicaron el paper cuyo título es la aclaración misma: "Does Asset
Allocation Policy Explain 40, 90, or 100 Percent of Performance?". Su punto: la discusión existe
porque **la gente está contestando tres preguntas distintas con el mismo número.**

| La pregunta | La respuesta |
|---|---|
| ¿Cuánto de la variación de MI cartera **en el tiempo** explica la asignación? | ~**90%** |
| ¿Cuánto de la diferencia **entre mi cartera y la tuya** explica la asignación? | ~**40%** |
| ¿Cuánto del **nivel** de retorno explica la asignación, en promedio? | ~**100%** |

Las tres son correctas y significan cosas completamente distintas.

El 90% dice: si tu cartera subió este trimestre, casi seguro fue porque los mercados en los que
estás parado subieron. Eso es cierto y es importante, pero es casi una tautología.

**El 40% es el número que responde la pregunta que en realidad te hacés.** Si tu cartera anduvo
distinto de la de tu vecino, sólo el 40% de esa diferencia viene de haber elegido distintas
proporciones; el 60% restante viene de selección, timing y costos. Y ese 60% es exactamente la
parte que el hilo declara irrelevante.

### 6.3 El agujero lógico del hilo

Hay un problema más profundo que el estadístico, y es este: **para dimensionar bien necesitás los
mismos pronósticos que necesitabas para elegir bien.**

El hilo plantea el tamaño de posición como si fuera una salida al problema de tener que pronosticar
— como si elegir *qué* comprar requiriera adivinar el futuro pero decidir *cuánto* fuera pura
matemática resuelta. No es así. La frontera eficiente **consume** retornos esperados,
volatilidades y correlaciones. Si no podés pronosticar cuál acción va a subir, tampoco podés
pronosticar los insumos que la frontera necesita. No escapaste del problema: lo moviste de lugar
y lo metiste adentro de una fórmula que lo disimula mejor.

La sección 5.4 muestra el costo de ese autoengaño: media décima de punto de error convierte una
cartera balanceada en una posición corta.

### 6.4 Lo que dice el propio Xia

Acá está el punto más incómodo para el hilo. El hilo usa a Xia como aval de que "el problema está
resuelto, la respuesta ganó el Nobel, es gratis". Xia cierra su clase diciendo literalmente lo
contrario:

> "Today is not what I want you to know that all the problems are solved. Right? So you say, oh,
> the problem's solved. The Nobel Prize was given. So let's just program them. **No.** You
> actually — it's a dynamic situation."

Y:

> "In the field of finance, and particularly in the quantitative finance, **it's not mechanical**.
> It's not like solving physics problems. It's not like you can get everything figured so it
> becomes predictable. [...] When you participate in the market, **you are changing the market**."

El hilo dice: la respuesta existe, es gratis, es la frontera eficiente, lo único que cuesta es no
saber. Xia dice: la respuesta no está, es dinámica, y el que crea que es mecánica se va a comer
un golpe.

### 6.5 Veredicto

**Lo que el hilo acierta:**

- El tamaño de posición está sistemáticamente subdiscutido frente a la selección de activos, y
  eso es un problema real. El ejemplo de 5.2 lo prueba con números: 100% del activo "seguro" es
  una cartera dominada, y el error no fue de selección.
- La correlación, y por lo tanto la interacción entre posiciones, es invisible si sólo pensás
  activo por activo. Ese punto ciego existe y es genuino.
- Las cinco ecuaciones son elementales, entran en una servilleta y son gratis. Cierto.

**Lo que el hilo exagera o rompe:**

- "Dimensionar es el trabajo entero." No. Es una parte grande y descuidada. El 40% de Ibbotson y
  Kaplan es la cifra honesta para la pregunta que a uno le importa.
- "La respuesta ganó el Nobel." La *formulación* ganó el Nobel. La *respuesta* requiere pronósticos
  que nadie tiene, y con datos reales el aparato no le gana a repartir en partes iguales
  (DeMiguel et al., 2009).
- El hilo omite las dos cosas que la evidencia sí muestra que mueven la aguja de forma confiable:
  **costos e impuestos**. Son las únicas variables que controlás con certeza. No aparecen.
- Y desmiente a su propio protagonista, que dedica el cierre de la clase a advertir exactamente
  contra la lectura que el hilo hace.

**En una línea:** el hilo tiene un punto real, verificable y bien elegido, y después lo estira
hasta romperlo — inventando un alumno que no preguntó lo que sí preguntó, y poniendo en boca de
Xia una certeza que Xia rechaza expresamente.

---

## 7. Lo que no pude verificar

Explícito, como corresponde:

1. **El contador de vistas del video de la Clase 1.** YouTube bloquea el acceso automatizado.
   Sé que los cinco videos más vistos del canal de OCW sumaban 41,5 millones en agosto de 2022 y
   que ese video es el número 3, pero **el número individual no lo tengo**. "Millones de vistas"
   es plausible; no está confirmado.
2. **La lista actual de "Most Popular Courses" de OCW.** La página se arma con JavaScript y no
   pude extraer el contenido. Sé, por el texto de la propia página, que es un ranking de los 20
   cursos más visitados **del último mes**, no histórico. No puedo afirmar si 18.S096/18.642
   figura hoy.
3. **El título exacto y actual de Jake Xia en HMC.** La fuente de 2024 (ficha del curso 18.642)
   dice "managing director". Que dirigiera la cartera *beta* de mercados públicos viene de
   cobertura de prensa de alrededor de 2013–2017. **No pude confirmar el alcance exacto de su
   responsabilidad hoy.**
4. **El hilo original.** No lo leí en x.com — sin sesión devuelve HTTP 402. Trabajé sobre la
   transcripción que me pasaste. Si hay matices en el original que la transcripción no captura,
   no los vi.
5. **La afirmación sobre las intenciones de la industria** ("sólo espera que nunca hagas la cuenta
   vos mismo"). No es verificable. No es un hecho, es una opinión.
6. **"Casi nadie cambió cómo invierte"** después de ver el curso. No hay dato para eso. Es una
   afirmación sobre el comportamiento de millones de personas sin ninguna medición detrás.

---

## 8. Fuentes

**Harvard — fuentes primarias**

- [Financial Overview from the Vice President for Finance and the Treasurer, FY2025 (PDF)](https://finance.harvard.edu/sites/g/files/omnuum12671/files/2025-10/fy25-financial-overview.pdf) — valor del endowment (USD 56.930 M), retorno 11,9%, distribución USD 2.500 M = 37% de ingresos, "generally, the annual endowment payout is 5% of its market value", "more than 80% of its market value is legally restricted", 14.765 fondos, serie histórica de payout 2007–2025, desglose de destinos de la distribución, USD 629 M de investigación federal, USD 345 M no federal, 46% de filantropía (37% endowment + 9% uso corriente)
- [Harvard's Endowment — Financial Administration](https://finance.harvard.edu/endowment)
- [Financial Overview — Financial Administration](https://finance.harvard.edu/financial-overview) — desglose de ingresos 37/22/15/9/17
- [Fact Book: Enrollment — Harvard OIRA](https://oira.harvard.edu/factbook/fact-book-enrollment/) — 24.317 alumnos, otoño 2025

**Harvard — prensa**

- [Harvard's Endowment, Donations Rise—but the University Runs a Deficit — *Harvard Magazine*](https://www.harvardmagazine.com/university-finances/harvard-endowment-financial-report-fiscal-year-2025) — "5 percent annual distribution rate and annual inflation of 3 percent or so", USD 400 M de donaciones al endowment
- [Harvard Reports First Deficit Since Pandemic in Fiscal Year 2025 — *The Harvard Crimson*](https://www.thecrimson.com/article/2025/10/17/harvard-financial-report-2025/)
- [Current-Use Donations to Harvard Hit Record $629 Million — *The Harvard Crimson*](https://www.thecrimson.com/article/2025/10/17/harvard-financial-report-gifts-2025/)
- [Harvard Endowment Returns 11.9% in Fiscal 2025 — Markets Group](https://www.marketsgroup.org/news/harvard-endowment-returns-11-9-lifting-assets-to-56-9b)

**MIT OpenCourseWare — el curso de Xia**

- [18.S096 Topics in Mathematics with Applications in Finance, Fall 2013](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/)
- [Clase 16: Portfolio Management (Jake Xia) — video y transcripción](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/resources/lecture-16-portfolio-management/) — **fuente de todas las citas textuales de Xia**, incluido el ejercicio de la hoja en blanco y la pregunta del alumno
- [Notas de la Clase 16 (PDF)](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/d36136adb6ab4d3d841df5e31824bf81_MIT18_S096F13_lecnote16.pdf) — el índice: Introduction, Portfolio Theory, Risk Parity, **Limitations**
- [Syllabus de 18.642, Fall 2024](https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/pages/syllabus/) — Xia como "research affiliate in the MIT Department of Mathematics" y "managing director of Harvard Management Company"
- [Watch MIT's top 5 lectures of all time — MIT Open Learning (2/8/2022)](https://openlearning.mit.edu/news/watch-mits-top-5-lectures-all-time) — puesto 3, 41,5 millones de vistas combinadas
- [Most Popular Courses — MIT OCW](https://ocw.mit.edu/course-lists/most-popular-courses/) — "the 20 most visited courses on OCW over the past month"

**Jake Xia — trayectoria**

- [Harvard Management names new chief risk officer — *Pensions & Investments* (2013)](https://www.pionline.com/article/20130619/ONLINE/130619854/harvard-management-names-new-chief-risk-officer/)
- [Morgan Stanley Exec To Serve as HMC's Chief Risk Officer — *The Harvard Crimson* (2013)](https://www.thecrimson.com/article/2013/6/20/xia-hmc-ris-officer/)

**Teoría de carteras**

- [Premio en Ciencias Económicas 1990 — NobelPrize.org](https://www.nobelprize.org/prizes/economic-sciences/1990/press-release/) — Markowitz, Miller y Sharpe
- Michaud, R. (1989). "The Markowitz Optimization Enigma: Is 'Optimized' Optimal?", *Financial Analysts Journal* 45(1), 31–42 — [CFA Institute](https://rpc.cfainstitute.org/research/financial-analysts-journal/1989/the-markowitz-optimization-enigma-is-optimized-optimal)
- DeMiguel, V., Garlappi, L. y Uppal, R. (2009). "Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?", *The Review of Financial Studies* 22(5), 1915–1953 — [Oxford Academic](https://academic.oup.com/rfs/article-abstract/22/5/1915/1592901)
- Longin, F. y Solnik, B. (2001). "Extreme Correlation of International Equity Markets", *The Journal of Finance* 56(2), 649–676 — [Wiley](https://onlinelibrary.wiley.com/doi/10.1111/0022-1082.00340)
- Ibbotson, R. y Kaplan, P. (2000). "Does Asset Allocation Policy Explain 40, 90, or 100 Percent of Performance?", *Financial Analysts Journal* — [PDF](https://indexacapital.com/bundles/unaiadvisor/docs/papers/2000-Ibbbotson-Kaplan-Asset-Allocation-Explain.pdf)
- Brinson, Hood y Beebower (1986). "Determinants of Portfolio Performance" — discutido en [Setting the Record Straight on Asset Allocation, CFA Institute](https://rpc.cfainstitute.org/blogs/enterprising-investor/2012/setting-the-record-straight-on-asset-allocation)

---

*Todos los cálculos numéricos de este documento fueron verificados computacionalmente. Los datos
de Harvard corresponden al año fiscal 2025 (cerrado el 30/6/2025), el último informe publicado.
Documento cerrado el 6/8/2026.*
