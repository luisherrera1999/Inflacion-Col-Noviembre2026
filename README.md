# IPC Colombia – noviembre 2026 (PostgreSQL)

Limpieza, modelo de datos en SQL y hallazgos sobre la inflación en Colombia, a partir del anexo del **Índice de Precios al Consumidor (IPC)** publicado por el DANE (actualizado el 7 de diciembre de 2026).

El proyecto toma el Excel original (18 hojas con tablas anchas, encabezados de varias filas y textos mezclados con datos), lo convierte en **8 tablas limpias**, las carga en **PostgreSQL**, crea **tablas resumen** y documenta **9 hallazgos del mes, un análisis de impactos a 5 años (H10) y 3 puntos por mejorar**, cada uno con su consulta SQL y el resultado esperado.

## Resultado en una línea

La inflación anual llegó a **6,62 %** (5,30 % hace un año), empujada por energía, alimentos y restaurantes, con servicios y núcleo también al alza.

## Contenido del repositorio

```
ipc-colombia-nov2026/
├── README.md
├── .gitignore
├── data/
│   ├── raw/anex-IPC-nov2026.xlsx     # archivo original del DANE, sin tocar
│   ├── ipc_total_anual.csv           # 8 CSV limpios (UTF-8, punto decimal)
│   ├── divisiones.csv
│   ├── grupos_gasto.csv
│   ├── ciudades.csv
│   ├── ingresos.csv
│   ├── subclases.csv
│   ├── series_componentes.csv
│   └── sin_alimentos_ciudad.csv
├── sql/
│   ├── 01_esquema.sql                # esquema `ipc` y tablas con llaves y restricciones
│   ├── 02_carga_datos.sql            # \copy de los CSV
│   ├── 03_tabla_resumen.sql          # tabla y vistas resumen
│   ├── 04_hallazgos.sql              # hallazgos H1–H9 y mejoras M1–M3
│   ├── 05_validacion.sql             # controles de calidad (todos deben decir OK)
│   └── 06_impactos_5_anios.sql       # H10: qué ha movido más la inflación en 5 años
├── .github/
│   └── pull_request_template.md      # plantilla que GitHub carga al abrir un PR
├── scripts/
│   ├── run_all.sh                    # crea la BD y ejecuta todo en orden
│   └── publicar_github.sh            # primer push a GitHub
└── docs/
    └── IPC_nov2026_limpio_hallazgos.xlsx   # versión en Excel de los hallazgos y las tablas
```

## Requisitos

- PostgreSQL 12 o superior, con `psql` y `createdb` en el PATH.
- Un usuario con permiso para crear bases de datos.

## Cómo ejecutarlo

**Opción rápida** (desde la raíz del repositorio):

```bash
./scripts/run_all.sh
```

Crea la base `ipc_colombia` (o la que indiques en `PGDATABASE`), crea el esquema, carga los CSV, arma las tablas resumen, corre las validaciones y los hallazgos. En la primera ejecución verás avisos `NOTICE: table ... does not exist, skipping`: son normales.

**Paso a paso:**

```bash
createdb ipc_colombia
psql -d ipc_colombia -f sql/01_esquema.sql
psql -d ipc_colombia -f sql/02_carga_datos.sql      # ejecutar desde la raíz: las rutas son relativas
psql -d ipc_colombia -f sql/03_tabla_resumen.sql
psql -d ipc_colombia -f sql/05_validacion.sql       # todo debe decir OK
psql -d ipc_colombia -f sql/04_hallazgos.sql
psql -d ipc_colombia -f sql/06_impactos_5_anios.sql
```

> `02_carga_datos.sql` usa `\copy`, un comando de `psql` que lee los archivos en tu equipo. No funciona pegado en un editor gráfico que no sea `psql`; en ese caso usa la función de importar CSV de tu herramienta.

Los scripts son re-ejecutables: borran y recrean las tablas.

## Modelo de datos (esquema `ipc`)

| Tabla | Qué contiene | Filas |
|---|---|---|
| `ipc_total_anual` | IPC total por año (valor de noviembre) | 10 |
| `divisiones` | 12 divisiones de gasto + fila `Total`: ponderación, variación, contribución y participación | 13 |
| `grupos_gasto` | Divisiones y grupos de gasto con código COICOP | 54 |
| `ciudades` | Ciudad × división, formato largo (mensual, año corrido, anual) | 312 |
| `ingresos` | Pobres, vulnerables, clase media, ingresos altos y total | 5 |
| `subclases` | 188 subclases con índice, variación y contribución | 188 |
| `series_componentes` | Series mensuales ene-2009 a nov-2026 de 8 componentes | 1.720 |
| `sin_alimentos_ciudad` | IPC sin alimentos por ciudad (variación mensual) | 24 |
| `resumen_inflacion` | **Tabla resumen** por división (creada en `03`) | 12 |
| `impactos_5_anios` | Pico, mínimo, volatilidad y aceleración por componente, nov-2021 a nov-2026 (creada en `06`) | 7 |
| `v_resumen_ciudades`, `v_resumen_componentes` | **Vistas resumen** por ciudad y por componente | – |

Unidades: variaciones y participaciones en **%**; contribuciones en **puntos porcentuales (pp)**; índice con base diciembre de 2018 = 100.

## Proceso de limpieza

| # | Hoja(s) | Problema | Qué se hizo |
|---|---|---|---|
| 1 | Índice, NO APLICA | Hojas sin datos | Se omitieron |
| 2 | 2 a 7 | Encabezados de 2 a 3 filas y filas vacías al inicio | Se ubicó el encabezado por contenido |
| 3 | 4, 5, 6 | Formato ancho (ciudades en filas, 13 columnas de divisiones) en tres hojas | Se unieron en una tabla larga de 312 filas |
| 4 | 4, 5, 6, 9 | Ciudades con nombres distintos: `Bogotá D.C.` / `Bogotá, D.C.`, `Cartagena` / `Cartagena De Indias`, `Otras áreas urbanas` / `Otras Areas Urbanas`, `IPC Total` / `Total IPC` | Se estandarizaron; el total es `Total nacional` |
| 5 | 9 | Números guardados como texto con coma decimal (`"0,42"`) | Se convirtieron a número |
| 6 | 10 | Dos tablas lado a lado en la misma hoja | Se separaron en dos series |
| 7 | 11 | Dos meses (may-2019, abr-2024) con espacio al final; un filtro simple los descartaba | Se recortaron espacios: la serie quedó completa (215 meses) |
| 8 | 10 a 16 | Año y mes en columnas separadas, sin fecha real | Columna `fecha` (primer día del mes) |
| 9 | 2, 4 a 8 | Mayúsculas inconsistentes en nombres | Se normalizaron |
| 10 | 8 | Nombres de subclase muy largos y 15 con espacios sobrantes | Limpieza y columna `subclase_corta` |
| 11 | 10 a 16 | `var_anual` vacía en 2009 y, en `IPC sin alimentos (histórico)`, también en 2019 (cambio de nomenclatura) | Se dejó vacío (`NULL`); no se rellenó con ceros |

## Hallazgos

Cifras de noviembre de 2026. Cada hallazgo tiene su consulta en [`sql/04_hallazgos.sql`](sql/04_hallazgos.sql), con el resultado esperado en el comentario.

| # | Hallazgo | Resultado |
|---|---|---|
| **H1** | **La inflación se está acelerando** | Anual 6,62 % vs 5,30 % en nov-2025 (+1,32 pp), la más alta de las noviembres desde 2023 (10,15 %). Variación mensual 0,37 % vs 0,07 % |
| **H2** | **Tres divisiones explican ~69 % de la inflación anual** | Vivienda y servicios públicos 29,27 %, alimentos 23,49 %, restaurantes y hoteles 16,39 % (acumulado 69,15 %). Restaurantes aporta 1,74 veces lo que pesa; alimentos, 1,56 |
| **H3** | **Noviembre fue un choque de energía** | Vivienda y servicios públicos explicó el 70,35 % de la variación mensual. Electricidad +4,01 % y gas +3,21 % en el mes. Energéticos: de 3,00 % a 6,30 % anual (venía en negativo entre feb y may de 2026) |
| **H4** | **La presión de fondo persiste** | Núcleo (sin energéticos ni alimentos) 5,46 % → 6,27 %; servicios 6,26 % → 7,75 %. Transporte urbano 10,65 %, comidas fuera del hogar 9,80 %, arriendos 5,14–5,30 % |
| **H5** | **Los bienes durables amortiguan** | Durables −2,68 % anual: vehículos −4,51 %, artefactos del hogar −4,72 %, equipo audiovisual −8,48 % |
| **H6** | **En alimentos hay choques puntuales** | Papas +102,16 % (aporta 0,31 pp), tomate +63,03 %, frutas frescas +19,02 %, carne de res +12,66 %. Bajan zanahoria −26,46 %, legumbres secas −12,92 %, cerdo −6,76 % |
| **H7** | **Pesa más en hogares pobres** | Pobres 6,80 % vs ingresos altos 6,46 % (0,34 pp de brecha) |
| **H8** | **Gran dispersión entre ciudades** | Armenia 7,83 %, Santa Marta 7,48 %, Bucaramanga 7,28 % vs Riohacha 5,16 % y Valledupar 5,18 %: 2,67 pp. Valledupar tuvo la mayor variación mensual (1,12 %) por alojamiento (+2,73 %) |
| **H9** | **El alza es concentrada** | De 188 subclases, 66 (35,1 %) suben por encima del total y 29 bajan de precio |

## Impactos en 5 años (H10)

Ventana: noviembre de 2021 a noviembre de 2026. Consultas en [`sql/06_impactos_5_anios.sql`](sql/06_impactos_5_anios.sql). Los datos muestran **qué componente se movió y cuándo**, no **por qué**: dólar, combustibles, clima y salario mínimo no están en el archivo.

| # | Impacto | Resultado |
|---|---|---|
| **1** | **Alimentos y bienes no durables (2021–2022)** | Origen del pico de 2022: los bienes no durables llegaron a 22,21 % (dic-2022) y los alimentos sumaron ~3,05 pp al total. En 2023 y 2024 restaron (−0,46 y −0,68 pp) y la inflación bajó de 12,53 % a 5,20 % |
| **2** | **Energía: el componente más volátil** | Pasó de 27,09 % (ene-2024) a −2,73 % (feb-2026) y hoy está en 6,30 %. Es el que más aceleró en 12 meses (+3,30 pp) |
| **3** | **Servicios: el piso que no baja** | Su pico llegó 9 meses después que el de los bienes no durables (9,51 % en sep-2023). Desde septiembre de 2022 no ha bajado de 6 % (51 meses seguidos; mínimo 6,02 %). Hoy: 7,75 % |
| **4** | **Bienes durables: suben y bajan con fuerza** | 16,82 % en ene-2023 y −5,32 % en ago-2024; hoy restan inflación (−2,68 %). Es un patrón típico de bienes importados, pero el dólar no está en el archivo, así que es una hipótesis |

El núcleo (sin energéticos ni alimentos) bajó a 5,46 % en noviembre de 2025 y volvió a 6,27 % en noviembre de 2026.

## Algo por mejorar

| # | Mejora | Detalle |
|---|---|---|
| **M1** | Reconciliar con divisiones, no con subclases | La suma de contribuciones por división da 6,62 pp (igual al total); la de subclases da 6,54 pp por redondeo en el origen |
| **M2** | Seguimiento mensual de servicios, energéticos y núcleo | Ver si la energía corrige en diciembre y enero; el núcleo muestra que la presión ya no es solo de oferta |
| **M3** | Medir poder adquisitivo | El archivo solo trae precios. `04_hallazgos.sql` crea `ipc.indicadores_externos` para cargar salario mínimo, tasa de cambio o tarifas de energía y cruzarlos con el IPC |

## Notas y límites

- Los datos son los publicados por el DANE; no se recalcularon variaciones, solo se limpiaron y reestructuraron.
- La participación acumulada de `resumen_inflacion` llega a 100,01 % por redondeo del origen.
- Los hallazgos describen noviembre de 2026; la tabla `ipc_total_anual` solo guarda el valor de noviembre de cada año.
- Los datos originales son del DANE (https://www.dane.gov.co); cita la fuente si los reutilizas.

## Contribuir: flujo de Pull Request

Un *push* sube tus commits a GitHub; un *Pull Request* (PR) es la solicitud para que esos commits se integren a `main` después de una revisión. Este es el proceso completo, de principio a fin.

### 1. Preparar el entorno (una sola vez)

- **Si tienes permisos de escritura en el repositorio:** clónalo.

  ```bash
  git clone https://github.com/TU_USUARIO/ipc-colombia-nov2026.git
  cd ipc-colombia-nov2026
  ```

- **Si no los tienes:** haz un *fork* desde el botón **Fork** de GitHub, clona tu copia y conecta el repositorio original como `upstream`.

  ```bash
  git clone https://github.com/TU_USUARIO/ipc-colombia-nov2026.git
  cd ipc-colombia-nov2026
  git remote add upstream https://github.com/USUARIO_ORIGINAL/ipc-colombia-nov2026.git
  ```

### 2. Actualizar `main` y crear una rama

Nunca trabajes directamente sobre `main`.

```bash
git checkout main
git pull origin main            # con fork: git pull upstream main
git checkout -b feature/h11-nueva-consulta
```

Nombres de rama sugeridos: `feature/...` (consulta o análisis nuevo), `fix/...` (corrección), `data/...` (datos) y `docs/...` (documentación).

### 3. Hacer el cambio y probarlo

1. Edita los archivos (por ejemplo, agrega una consulta en `sql/04_hallazgos.sql` con su pregunta y su **resultado esperado** en el comentario).
2. Prueba todo desde cero:

   ```bash
   ./scripts/run_all.sh
   ```

3. Confirma que todos los controles de `sql/05_validacion.sql` dicen `OK`.
4. Si cambiaste datos en `data/`, actualiza también los conteos esperados en `02_carga_datos.sql` y `05_validacion.sql`; si cambiaste cifras o hallazgos, actualiza este README.

### 4. Confirmar los cambios (commit)

```bash
git status                      # revisa qué cambió
git add sql/ README.md          # agrega solo lo que corresponde
git commit -m "Agrega H11: efecto del dólar en bienes durables"
```

Mensajes de commit: en una línea, en presente y diciendo qué hace el cambio (`Agrega ...`, `Corrige ...`, `Actualiza ...`).

### 5. Subir la rama (push)

```bash
git push -u origin feature/h11-nueva-consulta
```

La opción `-u` conecta tu rama local con la remota; los siguientes `git push` ya no necesitan argumentos.

### 6. Abrir el Pull Request

**Desde la web:** entra al repositorio en GitHub. Verás un aviso amarillo con el botón **Compare & pull request**; púlsalo. Si no aparece, ve a la pestaña **Pull requests → New pull request**, elige como *base* `main` y como *compare* tu rama.

**Desde la terminal** (con [GitHub CLI](https://cli.github.com/), después de `gh auth login`):

```bash
gh pr create --base main --head feature/h11-nueva-consulta \
  --title "Agrega H11: efecto del dólar en bienes durables" \
  --body "Agrega la consulta H11 con su resultado esperado. run_all.sh pasa y la validación da OK."
```

Al abrir el PR, GitHub carga la plantilla de [`.github/pull_request_template.md`](.github/pull_request_template.md). Complétala: qué cambia, el tipo de cambio, la lista de verificación y la salida de la prueba.

### 7. Revisión y ajustes

- Quien revise puede dejar comentarios. Para responder con cambios, haz commits en **la misma rama** y vuelve a hacer `git push`: el PR se actualiza solo.
- Resuelve las conversaciones y, cuando haya aprobación, el PR queda listo para integrarse.

### 8. Integrar (merge) y limpiar

1. Pulsa **Merge pull request** (se recomienda *Squash and merge* para dejar un solo commit por PR).
2. Borra la rama desde el botón **Delete branch** de GitHub.
3. Actualiza tu copia local:

   ```bash
   git checkout main
   git pull origin main            # con fork: git pull upstream main && git push origin main
   git branch -d feature/h11-nueva-consulta
   ```

### Si algo sale mal

| Situación | Qué hacer |
|---|---|
| `git push` pide credenciales | Usa un *Personal Access Token* como contraseña o autentícate con `gh auth login` |
| `rejected ... non-fast-forward` | `git pull --rebase origin main` y vuelve a hacer `git push` |
| Conflictos al actualizar la rama | Abre los archivos marcados con `<<<<<<<`, deja la versión correcta, luego `git add .` y `git rebase --continue` |
| Hiciste commits en `main` por error | Crea una rama desde ahí (`git checkout -b feature/...`) y abre el PR desde esa rama |
| `run_all.sh` falla | Lee el error de `psql`; los scripts son re-ejecutables, así que puedes corregir y repetir |
