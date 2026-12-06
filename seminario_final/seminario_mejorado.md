---
title: "Seminario Asignatura"
subtitle: "Bases de Datos"
author: "Carla Güemes Dai & Victoria Caba"
date: "2026-12-06"
output: 
  html_document:
    theme: flatly
    highlight: tango
    toc: true
    numero_sections: true
    code_folding: show
    df_print: paged
    css: estilos.css
    keep_md: true
    self_contained: true
---

# Crear una conexión a una BBDD local usando R

Para poder ejecutar los comandos de `sql` en un documento RMarkdown, deberemos utilizar los paquetes `DBI` y `RPostgres`.

A continuación se detalla los pasos necesarios para generar una conexión local.


``` r
# Cargar el paquete RPostgres
library(DBI)
library(RPostgres)

# Conectar a la base de datos PostgreSQL
con <- dbConnect(RPostgres::Postgres(),
                 dbname = "postgres",  # Nombre de la base de datos
                 host = "localhost",           # Dirección del host
                 port = 5432,                  # Puerto de PostgreSQL
                 user = "postgres",          # Tu usuario de PostgreSQL
                 password = "postgres")   # Tu contraseña de PostgreSQL
```


#Índice 

- **Objetivo**
- **Introducción**
- **Preguntas**


##Objetivo
Busamos una mejor compresión sobre la genética en especifico el comportamiento de los aminoácidos y los genes ante alteraciones y enfermedades.


## Introducción

Estos datos se corresponden a un ejemplo sintético (*i.e.* ficticio) de **genética molécular**.

En total se crearon 7 **referencias**.



1.  **Referencia cadena_arn**: nos indica las distintas cadenas de ARN que forman codones
2.  **Referencia codones**: Nos indica el nombre del codón con su nombre de aminoácido
3.  **Referencia cromosomas**:catálogo de cromosomas válidos (1-22, X, Y).
4.  **Referencia enfermedades**: Registra cada patología con el cromosoma afectado y el número de mutaciones presentes
5.  **Referencia genes**: guarda cada gen con el cromosoma en el que se encuentra
6.  **Referencia de mutaciones**: lisra las mutaciones registradas de cada patología y la proteína afectada
7.  **Referencia tipo_mutacion**: indica el tipo de mutación de cada patología y la proteína afectada


## Objetivos/Preguntas

A continuación se responderán las siguientes preguntas:

1.  ¿Cuál es el número total de mutaciones por cada cromosoma afectado, ordenado de mayor a menor?
2.  ¿Qué patologías tienen un mínimo de 48 mutaciones y cuantas proteínas llega a afectar?  
3.  ¿Qué tipo de mutación en más frecuente?
4. ¿Qué aminoácido está codificado por más de un codón?

### Esquema relacional


``` r
install.packages("DiagrammeR")
library(DiagrammeR)
```
`

``` r
library(DiagrammeR)

grViz("
digraph esquema {

  graph [rankdir = TB]

  node [shape = box, style = filled,
        fillcolor = lightblue]

  # Tablas
  Cromosomas
  Genes
  Enfermedades
  Mutaciones
  Tipo_Mutacion
  Codones
  Cadena_ARN

  # Relaciones
  Cromosomas -> Genes
    [label = '1:N']

  Cromosomas -> Enfermedades
    [label = '1:N']

  Enfermedades -> Mutaciones
    [label = '1:N']

  Enfermedades -> Tipo_Mutacion
    [label = '1:1']

  Codones -> Cadena_ARN
    [label = '1:N']
    
  Codones -> Mutaciones
  [label = '1:N']

}
")
```

```{=html}
<div class="grViz html-widget html-fill-item" id="htmlwidget-a2bd84fba38d8bc45f91" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-a2bd84fba38d8bc45f91">{"x":{"diagram":"\ndigraph esquema {\n\n  graph [rankdir = TB]\n\n  node [shape = box, style = filled,\n        fillcolor = lightblue]\n\n  # Tablas\n  Cromosomas\n  Genes\n  Enfermedades\n  Mutaciones\n  Tipo_Mutacion\n  Codones\n  Cadena_ARN\n\n  # Relaciones\n  Cromosomas -> Genes\n    [label = \"1:N\"]\n\n  Cromosomas -> Enfermedades\n    [label = \"1:N\"]\n\n  Enfermedades -> Mutaciones\n    [label = \"1:N\"]\n\n  Enfermedades -> Tipo_Mutacion\n    [label = \"1:1\"]\n\n  Codones -> Cadena_ARN\n    [label = \"1:N\"]\n    \n  Codones -> Mutaciones\n  [label = \"1:N\"]\n\n}\n","config":{"engine":"dot","options":null}},"evals":[],"jsHooks":[]}</script>
```

### Creación de Referencias

####**Referencia de cromosomas**

``` r
dbExecute(con,"
  CREATE TABLE cromosomas (
    cromosoma varchar(2) PRIMARY KEY,
    
    CONSTRAINT ck_cromosoma_valido CHECK (cromosoma ~ '^([1-9]|1[0-9]|2[0-2]|X|Y)$')
  );
          ")
```

```
## [1] 0
```

Añadimos tuplas

``` r
dbExecute(con, "
INSERT INTO cromosomas (cromosoma)
SELECT g::text FROM generate_series(1, 22) AS g
UNION ALL SELECT 'X'
UNION ALL SELECT 'Y';
")
```

```
## [1] 24
```

Mostramos la referencia

``` r
dbGetQuery(con,"
         SELECT * FROM cromosomas; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["cromosoma"],"name":[1],"type":["chr"],"align":["left"]}],"data":[{"1":"1"},{"1":"2"},{"1":"3"},{"1":"4"},{"1":"5"},{"1":"6"},{"1":"7"},{"1":"8"},{"1":"9"},{"1":"10"},{"1":"11"},{"1":"12"},{"1":"13"},{"1":"14"},{"1":"15"},{"1":"16"},{"1":"17"},{"1":"18"},{"1":"19"},{"1":"20"},{"1":"21"},{"1":"22"},{"1":"X"},{"1":"Y"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>

#### **Referencia  de codones**



``` r
dbExecute(con, "
CREATE TABLE codones(

  abreviatura char(3) PRIMARY KEY,
  nombre varchar(15) NOT NULL UNIQUE
  
)
          ")
```

```
## [1] 0
```

Añadimos las tuplas


``` r
dbExecute(con, "
INSERT INTO codones(abreviatura, nombre)
VALUES
('Ala', 'Alanina'),
('Arg', 'Arginina'),
('Asn', 'Asparagina'),
('Asp', 'Ácido aspártico'),
('Cys', 'Cisteína'),
('Gln', 'Glutamina'),
('Glu', 'Ácido glutámico'),
('Gly', 'Glicina'),
('His', 'Histidina'),
('Ile', 'Isoleucina'),
('Leu', 'Leucina'),
('Lys', 'Lisina'),
('Met', 'Metionina'),
('Phe', 'Fenilalanina'),
('Pro', 'Prolina'),
('Ser', 'Serina'),
('Thr', 'Treonina'),
('Trp', 'Triptófano'),
('Tyr', 'Tirosina'),
('Val', 'Valina');

          ")
```

```
## [1] 20
```

Mostramos la referencia


``` r
dbGetQuery(con,"
         SELECT * FROM codones; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["abreviatura"],"name":[1],"type":["chr"],"align":["left"]},{"label":["nombre"],"name":[2],"type":["chr"],"align":["left"]}],"data":[{"1":"Ala","2":"Alanina"},{"1":"Arg","2":"Arginina"},{"1":"Asn","2":"Asparagina"},{"1":"Asp","2":"Ácido aspártico"},{"1":"Cys","2":"Cisteína"},{"1":"Gln","2":"Glutamina"},{"1":"Glu","2":"Ácido glutámico"},{"1":"Gly","2":"Glicina"},{"1":"His","2":"Histidina"},{"1":"Ile","2":"Isoleucina"},{"1":"Leu","2":"Leucina"},{"1":"Lys","2":"Lisina"},{"1":"Met","2":"Metionina"},{"1":"Phe","2":"Fenilalanina"},{"1":"Pro","2":"Prolina"},{"1":"Ser","2":"Serina"},{"1":"Thr","2":"Treonina"},{"1":"Trp","2":"Triptófano"},{"1":"Tyr","2":"Tirosina"},{"1":"Val","2":"Valina"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>

#### **Referencia Cadena de ARN**


``` r
# Crear tabla 'Cadena_ARN'
dbExecute(con, "
CREATE TABLE Cadena_ARN (
   
    primer_nucleotido Char(1) not null,
    segundo_nucleotido Char (1) not null,
    tercer_nucleotido Char(1) not null,
    arn char(3) PRIMARY KEY,
    aminoacido Char(3),
    es_inicio boolean NOT NULL DEFAULT FALSE,
    
    CONSTRAINT fk_arn_aminoacido FOREIGN KEY(aminoacido) REFERENCES codones(abreviatura) ON UPDATE CASCADE ON DELETE RESTRICT,
    
    CONSTRAINT ck_arn_nucleotidos CHECK (
        primer_nucleotido  IN ('A','C','G','U') AND
        segundo_nucleotido IN ('A','C','G','U') AND
        tercer_nucleotido  IN ('A','C','G','U')),
        
    CONSTRAINT ck_arn_inicio CHECK (NOT es_inicio OR aminoacido IS NOT NULL)
    
);
")
```

```
## [1] 0
```


Añadimos tuplas


``` r
dbExecute(con, "
INSERT INTO cadena_arn
(primer_nucleotido, segundo_nucleotido, tercer_nucleotido, arn, aminoacido)
VALUES
('U', 'U', 'U', 'UUU', 'Phe'),
('U', 'U', 'C', 'UUC', 'Phe'),
('U', 'U', 'A', 'UUA', 'Leu'),
('U', 'U', 'G', 'UUG', 'Leu'),

('U', 'C', 'U', 'UCU', 'Ser'),
('U', 'C', 'C', 'UCC', 'Ser'),
('U', 'C', 'A', 'UCA', 'Ser'),
('U', 'C', 'G', 'UCG', 'Ser'),

('U', 'A', 'U', 'UAU', 'Tyr'),
('U', 'A', 'C', 'UAC', 'Tyr'),
('U', 'A', 'A', 'UAA', NULL),
('U', 'A', 'G', 'UAG', NULL),

('U', 'G', 'U', 'UGU', 'Cys'),
('U', 'G', 'C', 'UGC', 'Cys'),
('U', 'G', 'A', 'UGA', NULL),
('U', 'G', 'G', 'UGG', 'Trp'),

('C', 'U', 'U', 'CUU', 'Leu'),
('C', 'U', 'C', 'CUC', 'Leu'),
('C', 'U', 'A', 'CUA', 'Leu'),
('C', 'U', 'G', 'CUG', 'Leu'),

('C', 'C', 'U', 'CCU', 'Pro'),
('C', 'C', 'C', 'CCC', 'Pro'),
('C', 'C', 'A', 'CCA', 'Pro'),
('C', 'C', 'G', 'CCG', 'Pro'),

('C', 'A', 'U', 'CAU', 'His'),
('C', 'A', 'C', 'CAC', 'His'),
('C', 'A', 'A', 'CAA', 'Gln'),
('C', 'A', 'G', 'CAG', 'Gln'),

('C', 'G', 'U', 'CGU', 'Arg'),
('C', 'G', 'C', 'CGC', 'Arg'),
('C', 'G', 'A', 'CGA', 'Arg'),
('C', 'G', 'G', 'CGG', 'Arg'),

('A', 'U', 'U', 'AUU', 'Ile'),
('A', 'U', 'C', 'AUC', 'Ile'),
('A', 'U', 'A', 'AUA', 'Ile'),
('A', 'U', 'G', 'AUG', 'Met'),

('A', 'C', 'U', 'ACU', 'Thr'),
('A', 'C', 'C', 'ACC', 'Thr'),
('A', 'C', 'A', 'ACA', 'Thr'),
('A', 'C', 'G', 'ACG', 'Thr'),

('A', 'A', 'U', 'AAU', 'Asn'),
('A', 'A', 'C', 'AAC', 'Asn'),
('A', 'A', 'A', 'AAA', 'Lys'),
('A', 'A', 'G', 'AAG', 'Lys'),

('A', 'G', 'U', 'AGU', 'Ser'),
('A', 'G', 'C', 'AGC', 'Ser'),
('A', 'G', 'A', 'AGA', 'Arg'),
('A', 'G', 'G', 'AGG', 'Arg'),

('G', 'U', 'U', 'GUU', 'Val'),
('G', 'U', 'C', 'GUC', 'Val'),
('G', 'U', 'A', 'GUA', 'Val'),
('G', 'U', 'G', 'GUG', 'Val'),

('G', 'C', 'U', 'GCU', 'Ala'),
('G', 'C', 'C', 'GCC', 'Ala'),
('G', 'C', 'A', 'GCA', 'Ala'),
('G', 'C', 'G', 'GCG', 'Ala'),

('G', 'A', 'U', 'GAU', 'Asp'),
('G', 'A', 'C', 'GAC', 'Asp'),
('G', 'A', 'A', 'GAA', 'Glu'),
('G', 'A', 'G', 'GAG', 'Glu'),

('G', 'G', 'U', 'GGU', 'Gly'),
('G', 'G', 'C', 'GGC', 'Gly'),
('G', 'G', 'A', 'GGA', 'Gly'),
('G', 'G', 'G', 'GGG', 'Gly')
;
          ")
```

```
## [1] 64
```

Mostramos la referencia


``` r
dbGetQuery(con,"
         SELECT * FROM cadena_ARN; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["primer_nucleotido"],"name":[1],"type":["chr"],"align":["left"]},{"label":["segundo_nucleotido"],"name":[2],"type":["chr"],"align":["left"]},{"label":["tercer_nucleotido"],"name":[3],"type":["chr"],"align":["left"]},{"label":["arn"],"name":[4],"type":["chr"],"align":["left"]},{"label":["aminoacido"],"name":[5],"type":["chr"],"align":["left"]},{"label":["es_inicio"],"name":[6],"type":["lgl"],"align":["right"]}],"data":[{"1":"U","2":"U","3":"U","4":"UUU","5":"Phe","6":"FALSE"},{"1":"U","2":"U","3":"C","4":"UUC","5":"Phe","6":"FALSE"},{"1":"U","2":"U","3":"A","4":"UUA","5":"Leu","6":"FALSE"},{"1":"U","2":"U","3":"G","4":"UUG","5":"Leu","6":"FALSE"},{"1":"U","2":"C","3":"U","4":"UCU","5":"Ser","6":"FALSE"},{"1":"U","2":"C","3":"C","4":"UCC","5":"Ser","6":"FALSE"},{"1":"U","2":"C","3":"A","4":"UCA","5":"Ser","6":"FALSE"},{"1":"U","2":"C","3":"G","4":"UCG","5":"Ser","6":"FALSE"},{"1":"U","2":"A","3":"U","4":"UAU","5":"Tyr","6":"FALSE"},{"1":"U","2":"A","3":"C","4":"UAC","5":"Tyr","6":"FALSE"},{"1":"U","2":"A","3":"A","4":"UAA","5":"NA","6":"FALSE"},{"1":"U","2":"A","3":"G","4":"UAG","5":"NA","6":"FALSE"},{"1":"U","2":"G","3":"U","4":"UGU","5":"Cys","6":"FALSE"},{"1":"U","2":"G","3":"C","4":"UGC","5":"Cys","6":"FALSE"},{"1":"U","2":"G","3":"A","4":"UGA","5":"NA","6":"FALSE"},{"1":"U","2":"G","3":"G","4":"UGG","5":"Trp","6":"FALSE"},{"1":"C","2":"U","3":"U","4":"CUU","5":"Leu","6":"FALSE"},{"1":"C","2":"U","3":"C","4":"CUC","5":"Leu","6":"FALSE"},{"1":"C","2":"U","3":"A","4":"CUA","5":"Leu","6":"FALSE"},{"1":"C","2":"U","3":"G","4":"CUG","5":"Leu","6":"FALSE"},{"1":"C","2":"C","3":"U","4":"CCU","5":"Pro","6":"FALSE"},{"1":"C","2":"C","3":"C","4":"CCC","5":"Pro","6":"FALSE"},{"1":"C","2":"C","3":"A","4":"CCA","5":"Pro","6":"FALSE"},{"1":"C","2":"C","3":"G","4":"CCG","5":"Pro","6":"FALSE"},{"1":"C","2":"A","3":"U","4":"CAU","5":"His","6":"FALSE"},{"1":"C","2":"A","3":"C","4":"CAC","5":"His","6":"FALSE"},{"1":"C","2":"A","3":"A","4":"CAA","5":"Gln","6":"FALSE"},{"1":"C","2":"A","3":"G","4":"CAG","5":"Gln","6":"FALSE"},{"1":"C","2":"G","3":"U","4":"CGU","5":"Arg","6":"FALSE"},{"1":"C","2":"G","3":"C","4":"CGC","5":"Arg","6":"FALSE"},{"1":"C","2":"G","3":"A","4":"CGA","5":"Arg","6":"FALSE"},{"1":"C","2":"G","3":"G","4":"CGG","5":"Arg","6":"FALSE"},{"1":"A","2":"U","3":"U","4":"AUU","5":"Ile","6":"FALSE"},{"1":"A","2":"U","3":"C","4":"AUC","5":"Ile","6":"FALSE"},{"1":"A","2":"U","3":"A","4":"AUA","5":"Ile","6":"FALSE"},{"1":"A","2":"U","3":"G","4":"AUG","5":"Met","6":"FALSE"},{"1":"A","2":"C","3":"U","4":"ACU","5":"Thr","6":"FALSE"},{"1":"A","2":"C","3":"C","4":"ACC","5":"Thr","6":"FALSE"},{"1":"A","2":"C","3":"A","4":"ACA","5":"Thr","6":"FALSE"},{"1":"A","2":"C","3":"G","4":"ACG","5":"Thr","6":"FALSE"},{"1":"A","2":"A","3":"U","4":"AAU","5":"Asn","6":"FALSE"},{"1":"A","2":"A","3":"C","4":"AAC","5":"Asn","6":"FALSE"},{"1":"A","2":"A","3":"A","4":"AAA","5":"Lys","6":"FALSE"},{"1":"A","2":"A","3":"G","4":"AAG","5":"Lys","6":"FALSE"},{"1":"A","2":"G","3":"U","4":"AGU","5":"Ser","6":"FALSE"},{"1":"A","2":"G","3":"C","4":"AGC","5":"Ser","6":"FALSE"},{"1":"A","2":"G","3":"A","4":"AGA","5":"Arg","6":"FALSE"},{"1":"A","2":"G","3":"G","4":"AGG","5":"Arg","6":"FALSE"},{"1":"G","2":"U","3":"U","4":"GUU","5":"Val","6":"FALSE"},{"1":"G","2":"U","3":"C","4":"GUC","5":"Val","6":"FALSE"},{"1":"G","2":"U","3":"A","4":"GUA","5":"Val","6":"FALSE"},{"1":"G","2":"U","3":"G","4":"GUG","5":"Val","6":"FALSE"},{"1":"G","2":"C","3":"U","4":"GCU","5":"Ala","6":"FALSE"},{"1":"G","2":"C","3":"C","4":"GCC","5":"Ala","6":"FALSE"},{"1":"G","2":"C","3":"A","4":"GCA","5":"Ala","6":"FALSE"},{"1":"G","2":"C","3":"G","4":"GCG","5":"Ala","6":"FALSE"},{"1":"G","2":"A","3":"U","4":"GAU","5":"Asp","6":"FALSE"},{"1":"G","2":"A","3":"C","4":"GAC","5":"Asp","6":"FALSE"},{"1":"G","2":"A","3":"A","4":"GAA","5":"Glu","6":"FALSE"},{"1":"G","2":"A","3":"G","4":"GAG","5":"Glu","6":"FALSE"},{"1":"G","2":"G","3":"U","4":"GGU","5":"Gly","6":"FALSE"},{"1":"G","2":"G","3":"C","4":"GGC","5":"Gly","6":"FALSE"},{"1":"G","2":"G","3":"A","4":"GGA","5":"Gly","6":"FALSE"},{"1":"G","2":"G","3":"G","4":"GGG","5":"Gly","6":"FALSE"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>



#### **Referencia de enfermedades**


``` r
dbExecute(con," 
  CREATE TABLE enfermedades(
  
    patologia text PRIMARY KEY,
    cromosoma_Afectado varchar(2) NOT NULL,
    numero_Mutaciones int NOT NULL DEFAULT 0,
    
    CONSTRAINT fk_enf_cromosoma FOREIGN KEY (cromosoma_afectado)
      REFERENCES cromosomas(cromosoma)
      ON UPDATE CASCADE ON DELETE RESTRICT,
    
    CONSTRAINT ck_enf_num_mutaciones CHECK (numero_mutaciones >= 0)
    
  );
  ")
```

```
## [1] 0
```
Añadimos tuplas


``` r
dbExecute(con, "
INSERT INTO enfermedades(patologia, cromosoma_Afectado, numero_Mutaciones)
VALUES
('Fibrosis quistica', '7', 1500),
('Anemia falciforme', '11', 320),
('Hemofilia A', 'X', 900),
('Enfermedad de Huntington', '4', 45),
('Distrofia muscular', 'X', 210),
('Fenilcetonuria', '12', 120),
('Talasemia', '11', 450),
('Albinismo', '11', 180),
('Sindrome de Marfan', '15', 95),
('Atrofia muscular espinal', '5', 275),
('Daltonismo', 'X', 80),
('Hipertricosis auricular', 'Y', 12),
('Sindrome de Down', '21', 250),
('Sindrome de Edwards', '18', 180),
('Sindrome de Patau', '13', 95),
('Sindrome de Turner', 'X', 120),
('Sindrome de Klinefelter', 'X', 85),
('Distrofia muscular de Duchenne', 'X', 350),
('Hemofilia B', 'X', 140),
('Ictiosis ligada al X', 'X', 75),
('Deficiencia de G6PD', 'X', 200),
('Neurofibromatosis tipo 1', '17', 280),
('Enfermedad de Tay-Sachs', '15', 110),
('Sindrome de Ehlers-Danlos', '2', 190),
('Esclerosis tuberosa', '9', 160),
('Enfermedad de Wilson', '13', 130),
('Retinoblastoma', '13', 220),
('Poliquistosis renal', '16', 170),
('Sindrome de Angelman', '15', 90),
('Sindrome de Prader-Willi', '15', 105),
('Leucodistrofia metacromatica', '22', 145),
('Sindrome de Noonan', '12', 165),
('Acondroplasia', '4', 230),
('Enfermedad de Gaucher', '1', 145),
('Sindrome de Rett', 'X', 190),
('Esclerosis lateral amiotrofica', '21', 310),
('Sindrome de Williams', '7', 125),
('Sindrome de DiGeorge', '22', 175),
('Enfermedad de Fabry', 'X', 95),
('Adrenoleucodistrofia', 'X', 155),
('Sindrome de Alport', 'X', 115),
('Ataxia de Friedreich', '9', 205),
('Hemocromatosis hereditaria', '6', 270),
('Sindrome de Li-Fraumeni', '17', 185),
('Enfermedad de Peutz-Jeghers', '19', 80),
('Sindrome de Waardenburg', '2', 135),
('Osteogenesis imperfecta', '17', 240),
('Sindrome de Apert', '10', 100),
('Enfermedad de Menkes', 'X', 70),
('Sindrome de Wiskott-Aldrich', 'X', 90),
('Hiperplasia suprarrenal congenita', '6', 220);

")
```

```
## [1] 51
```
Mostramos la referencia


``` r
dbGetQuery(con,"
         SELECT * FROM enfermedades; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["patologia"],"name":[1],"type":["chr"],"align":["left"]},{"label":["cromosoma_afectado"],"name":[2],"type":["chr"],"align":["left"]},{"label":["numero_mutaciones"],"name":[3],"type":["int"],"align":["right"]}],"data":[{"1":"Fibrosis quistica","2":"7","3":"1500"},{"1":"Anemia falciforme","2":"11","3":"320"},{"1":"Hemofilia A","2":"X","3":"900"},{"1":"Enfermedad de Huntington","2":"4","3":"45"},{"1":"Distrofia muscular","2":"X","3":"210"},{"1":"Fenilcetonuria","2":"12","3":"120"},{"1":"Talasemia","2":"11","3":"450"},{"1":"Albinismo","2":"11","3":"180"},{"1":"Sindrome de Marfan","2":"15","3":"95"},{"1":"Atrofia muscular espinal","2":"5","3":"275"},{"1":"Daltonismo","2":"X","3":"80"},{"1":"Hipertricosis auricular","2":"Y","3":"12"},{"1":"Sindrome de Down","2":"21","3":"250"},{"1":"Sindrome de Edwards","2":"18","3":"180"},{"1":"Sindrome de Patau","2":"13","3":"95"},{"1":"Sindrome de Turner","2":"X","3":"120"},{"1":"Sindrome de Klinefelter","2":"X","3":"85"},{"1":"Distrofia muscular de Duchenne","2":"X","3":"350"},{"1":"Hemofilia B","2":"X","3":"140"},{"1":"Ictiosis ligada al X","2":"X","3":"75"},{"1":"Deficiencia de G6PD","2":"X","3":"200"},{"1":"Neurofibromatosis tipo 1","2":"17","3":"280"},{"1":"Enfermedad de Tay-Sachs","2":"15","3":"110"},{"1":"Sindrome de Ehlers-Danlos","2":"2","3":"190"},{"1":"Esclerosis tuberosa","2":"9","3":"160"},{"1":"Enfermedad de Wilson","2":"13","3":"130"},{"1":"Retinoblastoma","2":"13","3":"220"},{"1":"Poliquistosis renal","2":"16","3":"170"},{"1":"Sindrome de Angelman","2":"15","3":"90"},{"1":"Sindrome de Prader-Willi","2":"15","3":"105"},{"1":"Leucodistrofia metacromatica","2":"22","3":"145"},{"1":"Sindrome de Noonan","2":"12","3":"165"},{"1":"Acondroplasia","2":"4","3":"230"},{"1":"Enfermedad de Gaucher","2":"1","3":"145"},{"1":"Sindrome de Rett","2":"X","3":"190"},{"1":"Esclerosis lateral amiotrofica","2":"21","3":"310"},{"1":"Sindrome de Williams","2":"7","3":"125"},{"1":"Sindrome de DiGeorge","2":"22","3":"175"},{"1":"Enfermedad de Fabry","2":"X","3":"95"},{"1":"Adrenoleucodistrofia","2":"X","3":"155"},{"1":"Sindrome de Alport","2":"X","3":"115"},{"1":"Ataxia de Friedreich","2":"9","3":"205"},{"1":"Hemocromatosis hereditaria","2":"6","3":"270"},{"1":"Sindrome de Li-Fraumeni","2":"17","3":"185"},{"1":"Enfermedad de Peutz-Jeghers","2":"19","3":"80"},{"1":"Sindrome de Waardenburg","2":"2","3":"135"},{"1":"Osteogenesis imperfecta","2":"17","3":"240"},{"1":"Sindrome de Apert","2":"10","3":"100"},{"1":"Enfermedad de Menkes","2":"X","3":"70"},{"1":"Sindrome de Wiskott-Aldrich","2":"X","3":"90"},{"1":"Hiperplasia suprarrenal congenita","2":"6","3":"220"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>


#### **Referencia  de mutaciones**


``` r
dbExecute(con," 
  CREATE TABLE mutaciones(
  
    id SERIAL NOT NULL PRIMARY KEY,
    patologia text NOT NULL,
    aminoacido_afectado char(3) NOT NULL,
    
    CONSTRAINT uq_mut_patologia_aminoacido UNIQUE (patologia, aminoacido_afectado),
    
    CONSTRAINT fk_mut_enfermedad FOREIGN KEY (patologia)
      REFERENCES enfermedades (patologia)
      ON UPDATE CASCADE ON DELETE CASCADE,
    
    CONSTRAINT fk_mut_aminoacido FOREIGN KEY (aminoacido_afectado) REFERENCES codones (abreviatura) ON UPDATE CASCADE ON DELETE RESTRICT
    
  );
  ")
```

```
## [1] 0
```
Añadimos las tuplas


``` r
dbExecute(con, "
INSERT INTO mutaciones(patologia, aminoacido_afectado)
VALUES
('Fibrosis quistica', 'Ala'),
('Anemia falciforme', 'Arg'),
('Hemofilia A', 'Asn'),
('Enfermedad de Huntington', 'Asp'),
('Distrofia muscular', 'Cys'),
('Fenilcetonuria', 'Gln'),
('Talasemia', 'Glu'),
('Albinismo', 'Gly'),
('Sindrome de Marfan', 'His'),
('Atrofia muscular espinal', 'Ile'),
('Daltonismo', 'Leu'),
('Hipertricosis auricular', 'Lys'),
('Sindrome de Down', 'Met'),
('Sindrome de Edwards', 'Phe'),
('Sindrome de Patau', 'Pro'),
('Sindrome de Turner', 'Ser'),
('Sindrome de Klinefelter', 'Thr'),
('Ictiosis ligada al X', 'Trp'),
('Deficiencia de G6PD', 'Tyr'),
('Neurofibromatosis tipo 1', 'Val'),
('Enfermedad de Tay-Sachs', 'Ala'),
('Enfermedad de Wilson', 'Arg'),
('Retinoblastoma', 'Asn'),
('Poliquistosis renal', 'Asp'),
('Sindrome de Angelman', 'Cys'),
('Sindrome de Noonan', 'Gln'),
('Acondroplasia', 'Glu'),
('Enfermedad de Gaucher', 'Gly'),
('Sindrome de Rett', 'His'),
('Ataxia de Friedreich', 'Ile'),
('Fibrosis quistica', 'Gly'),
('Fibrosis quistica', 'Val'),
('Anemia falciforme', 'Glu'),
('Anemia falciforme', 'Val'),
('Anemia falciforme', 'Leu'),
('Hemofilia A', 'Ser'),
('Hemofilia A', 'Tyr'),
('Hemofilia A', 'Arg'),
('Enfermedad de Huntington', 'Gln'),
('Enfermedad de Huntington', 'Pro'),
('Enfermedad de Huntington', 'Lys'),
('Distrofia muscular', 'Met'),
('Distrofia muscular', 'Thr'),
('Fenilcetonuria', 'Phe'),
('Fenilcetonuria', 'Tyr'),
('Fenilcetonuria', 'Asn'),
('Talasemia', 'His'),
('Talasemia', 'Gly'),
('Albinismo', 'Tyr'),
('Albinismo', 'Trp'),
('Albinismo', 'Met'),
('Sindrome de Marfan', 'Cys'),
('Sindrome de Marfan', 'Gly'),
('Sindrome de Marfan', 'Pro'),
('Atrofia muscular espinal', 'Ala'),
('Atrofia muscular espinal', 'Arg'),
('Atrofia muscular espinal', 'Ser'),
('Daltonismo', 'Ile'),
('Daltonismo', 'Val'),
('Enfermedad de Wilson', 'His'),
('Enfermedad de Wilson', 'Met'),
('Enfermedad de Wilson', 'Cys'),
('Acondroplasia', 'Gly'),
('Acondroplasia', 'Arg'),
('Sindrome de Rett', 'Pro'),
('Sindrome de Rett', 'Thr');

")
```

```
## [1] 66
```
Mostramos la referencia


``` r
dbGetQuery(con,"
         SELECT * FROM mutaciones; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["id"],"name":[1],"type":["int"],"align":["right"]},{"label":["patologia"],"name":[2],"type":["chr"],"align":["left"]},{"label":["aminoacido_afectado"],"name":[3],"type":["chr"],"align":["left"]}],"data":[{"1":"1","2":"Fibrosis quistica","3":"Ala"},{"1":"2","2":"Anemia falciforme","3":"Arg"},{"1":"3","2":"Hemofilia A","3":"Asn"},{"1":"4","2":"Enfermedad de Huntington","3":"Asp"},{"1":"5","2":"Distrofia muscular","3":"Cys"},{"1":"6","2":"Fenilcetonuria","3":"Gln"},{"1":"7","2":"Talasemia","3":"Glu"},{"1":"8","2":"Albinismo","3":"Gly"},{"1":"9","2":"Sindrome de Marfan","3":"His"},{"1":"10","2":"Atrofia muscular espinal","3":"Ile"},{"1":"11","2":"Daltonismo","3":"Leu"},{"1":"12","2":"Hipertricosis auricular","3":"Lys"},{"1":"13","2":"Sindrome de Down","3":"Met"},{"1":"14","2":"Sindrome de Edwards","3":"Phe"},{"1":"15","2":"Sindrome de Patau","3":"Pro"},{"1":"16","2":"Sindrome de Turner","3":"Ser"},{"1":"17","2":"Sindrome de Klinefelter","3":"Thr"},{"1":"18","2":"Ictiosis ligada al X","3":"Trp"},{"1":"19","2":"Deficiencia de G6PD","3":"Tyr"},{"1":"20","2":"Neurofibromatosis tipo 1","3":"Val"},{"1":"21","2":"Enfermedad de Tay-Sachs","3":"Ala"},{"1":"22","2":"Enfermedad de Wilson","3":"Arg"},{"1":"23","2":"Retinoblastoma","3":"Asn"},{"1":"24","2":"Poliquistosis renal","3":"Asp"},{"1":"25","2":"Sindrome de Angelman","3":"Cys"},{"1":"26","2":"Sindrome de Noonan","3":"Gln"},{"1":"27","2":"Acondroplasia","3":"Glu"},{"1":"28","2":"Enfermedad de Gaucher","3":"Gly"},{"1":"29","2":"Sindrome de Rett","3":"His"},{"1":"30","2":"Ataxia de Friedreich","3":"Ile"},{"1":"31","2":"Fibrosis quistica","3":"Gly"},{"1":"32","2":"Fibrosis quistica","3":"Val"},{"1":"33","2":"Anemia falciforme","3":"Glu"},{"1":"34","2":"Anemia falciforme","3":"Val"},{"1":"35","2":"Anemia falciforme","3":"Leu"},{"1":"36","2":"Hemofilia A","3":"Ser"},{"1":"37","2":"Hemofilia A","3":"Tyr"},{"1":"38","2":"Hemofilia A","3":"Arg"},{"1":"39","2":"Enfermedad de Huntington","3":"Gln"},{"1":"40","2":"Enfermedad de Huntington","3":"Pro"},{"1":"41","2":"Enfermedad de Huntington","3":"Lys"},{"1":"42","2":"Distrofia muscular","3":"Met"},{"1":"43","2":"Distrofia muscular","3":"Thr"},{"1":"44","2":"Fenilcetonuria","3":"Phe"},{"1":"45","2":"Fenilcetonuria","3":"Tyr"},{"1":"46","2":"Fenilcetonuria","3":"Asn"},{"1":"47","2":"Talasemia","3":"His"},{"1":"48","2":"Talasemia","3":"Gly"},{"1":"49","2":"Albinismo","3":"Tyr"},{"1":"50","2":"Albinismo","3":"Trp"},{"1":"51","2":"Albinismo","3":"Met"},{"1":"52","2":"Sindrome de Marfan","3":"Cys"},{"1":"53","2":"Sindrome de Marfan","3":"Gly"},{"1":"54","2":"Sindrome de Marfan","3":"Pro"},{"1":"55","2":"Atrofia muscular espinal","3":"Ala"},{"1":"56","2":"Atrofia muscular espinal","3":"Arg"},{"1":"57","2":"Atrofia muscular espinal","3":"Ser"},{"1":"58","2":"Daltonismo","3":"Ile"},{"1":"59","2":"Daltonismo","3":"Val"},{"1":"60","2":"Enfermedad de Wilson","3":"His"},{"1":"61","2":"Enfermedad de Wilson","3":"Met"},{"1":"62","2":"Enfermedad de Wilson","3":"Cys"},{"1":"63","2":"Acondroplasia","3":"Gly"},{"1":"64","2":"Acondroplasia","3":"Arg"},{"1":"65","2":"Sindrome de Rett","3":"Pro"},{"1":"66","2":"Sindrome de Rett","3":"Thr"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>

#### **Referencia de tipos de patologías**


``` r
dbExecute(con, "
CREATE TABLE genes(

  id_gen Serial Primary key,
  nombre_gen text NOT NULL UNIQUE,
  cromosoma Varchar(2) not null,
  
  CONSTRAINT fk_gen_cromosoma FOREIGN KEY (cromosoma) REFERENCES cromosomas (cromosoma) ON UPDATE CASCADE ON DELETE RESTRICT
  
  
);
          ")
```

```
## [1] 0
```
Añadimos tuplas

``` r
dbExecute(con, "
INSERT INTO genes (nombre_gen, cromosoma)
VALUES
('CFTR', '7'),
('HBB', '11'),
('F8', 'X'),
('HTT', '4'),
('DMD', 'X'),
('PAH', '12'),
('HBA1', '16'),
('TYR', '11'),
('FBN1', '15'),
('SMN1', '5'),
('OPN1LW', 'X'),
('G6PD', 'X'),
('NF1', '17'),
('HEXA', '15'),
('ATP7B', '13'),
('RB1', '13'),
('PKD1', '16'),
('UBE3A', '15'),
('PTPN11', '12'),
('FGFR3', '4'),
('GBA1', '1'),
('MECP2', 'X'),
('FXN', '9'),
('HFE', '6'),
('TP53', '17'),
('STK11', '19'),
('SOX10', '22'),
('COL1A1', '17'),
('FGFR2', '10'),
('ABCD1', 'X'),
('COL4A5', 'X'),
('SHOX', 'X'),
('AR', 'X'),
('FMR1', 'X'),
('MLH1', '3'),
('MSH2', '2'),
('KRAS', '12'),
('EGFR', '7'),
('MYC', '8'),
('BRAF', '7'),
('JAK2', '9'),
('VHL', '3'),
('RET', '10'),
('KIT', '4'),
('ALK', '2'),
('ROS1', '6'),
('MYH7', '14'),
('MYBPC3', '11'),
('KCNQ1', '11'),
('SCN5A', '3'),
('RYR2', '1'),
('LDLR', '19'),
('APOE', '19'),
('F5', '1'),
('F9', 'X'),
('SERPINA1', '14'),
('TTR', '18'),
('APP', '21'),
('PSEN1', '14'),
('PSEN2', '1'),
('SOD1', '21'),
('TSC1', '9'),
('TSC2', '16'),
('NF2', '22'),
('VWF', '12'),
('COL3A1', '2'),
('PKD2', '4'),
('OTC', 'X'),
('IDS', 'X'),
('GLA', 'X'),
('GALT', '9'),
('ALDH2', '12'),
('LEP', '7'),
('LEPR', '1'),
('INS', '11');

")
```

```
## [1] 75
```


``` r
dbExecute(con, "
   INSERT INTO genes (nombre_gen, cromosoma)
VALUES
('BRCA1', '17'),
('BRCA2', '13'),
('APC', '5'),
('ATM', '11'),
('CHEK2', '22'),
('PALB2', '16'),
('RAD51', '15'),
('ERBB2', '17'),
('CDH1', '16'),
('PTEN', '10'),
('SMAD4', '18'),
('MEN1', '11'),
('CDKN2A', '9'),
('RBM20', '10'),
('LMNA', '1'),
('PKP2', '12'),
('DSP', '6'),
('DSG2', '18'),
('DSC2', '18'),
('KCNH2', '7'),
('KCNJ2', '17'),
('CACNA1S', '1'),
('RYR1', '19'),
('COL2A1', '12'),
('COL5A1', '9'),
('TGFBR2', '3'),
('PAX6', '11'),
('GATA1', 'X'),
('SRY', 'Y');       
          ")
```

```
## [1] 29
```
Mostramos la Referencia


``` r
dbGetQuery(con,"
         SELECT * FROM genes; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["id_gen"],"name":[1],"type":["int"],"align":["right"]},{"label":["nombre_gen"],"name":[2],"type":["chr"],"align":["left"]},{"label":["cromosoma"],"name":[3],"type":["chr"],"align":["left"]}],"data":[{"1":"1","2":"CFTR","3":"7"},{"1":"2","2":"HBB","3":"11"},{"1":"3","2":"F8","3":"X"},{"1":"4","2":"HTT","3":"4"},{"1":"5","2":"DMD","3":"X"},{"1":"6","2":"PAH","3":"12"},{"1":"7","2":"HBA1","3":"16"},{"1":"8","2":"TYR","3":"11"},{"1":"9","2":"FBN1","3":"15"},{"1":"10","2":"SMN1","3":"5"},{"1":"11","2":"OPN1LW","3":"X"},{"1":"12","2":"G6PD","3":"X"},{"1":"13","2":"NF1","3":"17"},{"1":"14","2":"HEXA","3":"15"},{"1":"15","2":"ATP7B","3":"13"},{"1":"16","2":"RB1","3":"13"},{"1":"17","2":"PKD1","3":"16"},{"1":"18","2":"UBE3A","3":"15"},{"1":"19","2":"PTPN11","3":"12"},{"1":"20","2":"FGFR3","3":"4"},{"1":"21","2":"GBA1","3":"1"},{"1":"22","2":"MECP2","3":"X"},{"1":"23","2":"FXN","3":"9"},{"1":"24","2":"HFE","3":"6"},{"1":"25","2":"TP53","3":"17"},{"1":"26","2":"STK11","3":"19"},{"1":"27","2":"SOX10","3":"22"},{"1":"28","2":"COL1A1","3":"17"},{"1":"29","2":"FGFR2","3":"10"},{"1":"30","2":"ABCD1","3":"X"},{"1":"31","2":"COL4A5","3":"X"},{"1":"32","2":"SHOX","3":"X"},{"1":"33","2":"AR","3":"X"},{"1":"34","2":"FMR1","3":"X"},{"1":"35","2":"MLH1","3":"3"},{"1":"36","2":"MSH2","3":"2"},{"1":"37","2":"KRAS","3":"12"},{"1":"38","2":"EGFR","3":"7"},{"1":"39","2":"MYC","3":"8"},{"1":"40","2":"BRAF","3":"7"},{"1":"41","2":"JAK2","3":"9"},{"1":"42","2":"VHL","3":"3"},{"1":"43","2":"RET","3":"10"},{"1":"44","2":"KIT","3":"4"},{"1":"45","2":"ALK","3":"2"},{"1":"46","2":"ROS1","3":"6"},{"1":"47","2":"MYH7","3":"14"},{"1":"48","2":"MYBPC3","3":"11"},{"1":"49","2":"KCNQ1","3":"11"},{"1":"50","2":"SCN5A","3":"3"},{"1":"51","2":"RYR2","3":"1"},{"1":"52","2":"LDLR","3":"19"},{"1":"53","2":"APOE","3":"19"},{"1":"54","2":"F5","3":"1"},{"1":"55","2":"F9","3":"X"},{"1":"56","2":"SERPINA1","3":"14"},{"1":"57","2":"TTR","3":"18"},{"1":"58","2":"APP","3":"21"},{"1":"59","2":"PSEN1","3":"14"},{"1":"60","2":"PSEN2","3":"1"},{"1":"61","2":"SOD1","3":"21"},{"1":"62","2":"TSC1","3":"9"},{"1":"63","2":"TSC2","3":"16"},{"1":"64","2":"NF2","3":"22"},{"1":"65","2":"VWF","3":"12"},{"1":"66","2":"COL3A1","3":"2"},{"1":"67","2":"PKD2","3":"4"},{"1":"68","2":"OTC","3":"X"},{"1":"69","2":"IDS","3":"X"},{"1":"70","2":"GLA","3":"X"},{"1":"71","2":"GALT","3":"9"},{"1":"72","2":"ALDH2","3":"12"},{"1":"73","2":"LEP","3":"7"},{"1":"74","2":"LEPR","3":"1"},{"1":"75","2":"INS","3":"11"},{"1":"76","2":"BRCA1","3":"17"},{"1":"77","2":"BRCA2","3":"13"},{"1":"78","2":"APC","3":"5"},{"1":"79","2":"ATM","3":"11"},{"1":"80","2":"CHEK2","3":"22"},{"1":"81","2":"PALB2","3":"16"},{"1":"82","2":"RAD51","3":"15"},{"1":"83","2":"ERBB2","3":"17"},{"1":"84","2":"CDH1","3":"16"},{"1":"85","2":"PTEN","3":"10"},{"1":"86","2":"SMAD4","3":"18"},{"1":"87","2":"MEN1","3":"11"},{"1":"88","2":"CDKN2A","3":"9"},{"1":"89","2":"RBM20","3":"10"},{"1":"90","2":"LMNA","3":"1"},{"1":"91","2":"PKP2","3":"12"},{"1":"92","2":"DSP","3":"6"},{"1":"93","2":"DSG2","3":"18"},{"1":"94","2":"DSC2","3":"18"},{"1":"95","2":"KCNH2","3":"7"},{"1":"96","2":"KCNJ2","3":"17"},{"1":"97","2":"CACNA1S","3":"1"},{"1":"98","2":"RYR1","3":"19"},{"1":"99","2":"COL2A1","3":"12"},{"1":"100","2":"COL5A1","3":"9"},{"1":"101","2":"TGFBR2","3":"3"},{"1":"102","2":"PAX6","3":"11"},{"1":"103","2":"GATA1","3":"X"},{"1":"104","2":"SRY","3":"Y"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>

#### **Referencia de tipo de mutación**


``` r
dbExecute(con, "
CREATE TABLE tipo_mutacion(

  patologia text Primary key,
  nombre_mutacion text NOT NULL,
  descripcion_nombre_mutacion text,
  
  CONSTRAINT fk_tipo_enfermedad FOREIGN KEY (patologia) REFERENCES enfermedades (patologia) ON UPDATE CASCADE ON DELETE CASCADE
);
          ")
```

```
## [1] 0
```
Añadimos las tuplas


``` r
dbExecute(con, "
INSERT INTO tipo_mutacion
(patologia, nombre_mutacion, descripcion_nombre_mutacion)
VALUES
('Fibrosis quistica', 'Delecion', 'Perdida de tres nucleotidos en el gen CFTR'),
('Anemia falciforme', 'Sustitucion', 'Cambio de un nucleotido que provoca la sustitucion de glutamico por valina'),
('Hemofilia A', 'Inversion', 'Inversion de un fragmento del gen F8'),
('Enfermedad de Huntington', 'Expansion', 'Aumento del numero de repeticiones CAG'),
('Distrofia muscular', 'Delecion', 'Perdida de fragmentos del gen DMD'),
('Fenilcetonuria', 'Sustitucion', 'Cambio de un nucleotido en el gen PAH'),
('Talasemia', 'Delecion', 'Perdida de material genetico relacionado con la hemoglobina'),
('Albinismo', 'Sustitucion', 'Cambio de nucleotidos que altera la actividad de la tirosinasa'),
('Sindrome de Marfan', 'Sustitucion', 'Cambio de un nucleotido en el gen FBN1'),
('Atrofia muscular espinal', 'Delecion', 'Perdida de una copia funcional del gen SMN1'),
('Daltonismo', 'Sustitucion', 'Cambio en la secuencia del gen de las opsinas'),
('Hipertricosis auricular', 'Herencia ligada al Y', 'Alteracion hereditaria asociada al cromosoma Y'),
('Sindrome de Down', 'Trisomia', 'Presencia de una copia adicional del cromosoma 21'),
('Sindrome de Edwards', 'Trisomia', 'Presencia de una copia adicional del cromosoma 18'),
('Sindrome de Patau', 'Trisomia', 'Presencia de una copia adicional del cromosoma 13'),
('Sindrome de Turner', 'Monosomia', 'Ausencia total o parcial de un cromosoma X'),
('Sindrome de Klinefelter', 'Aneuploidia', 'Presencia de un cromosoma X adicional'),
('Ictiosis ligada al X', 'Delecion', 'Perdida de material genetico en el gen STS'),
('Deficiencia de G6PD', 'Sustitucion', 'Cambio de nucleotidos en el gen G6PD'),
('Neurofibromatosis tipo 1', 'Mutacion sin sentido', 'Aparicion de un codon de parada prematuro'),
('Enfermedad de Tay-Sachs', 'Insercion', 'Incorporacion de nucleotidos en el gen HEXA'),
('Enfermedad de Wilson', 'Sustitucion', 'Cambio de nucleotidos en el gen ATP7B'),
('Retinoblastoma', 'Delecion', 'Perdida de una region del gen RB1'),
('Poliquistosis renal', 'Mutacion sin sentido', 'Generacion de una señal de parada prematura en PKD1'),
('Sindrome de Angelman', 'Delecion', 'Perdida de una region del cromosoma 15'),
('Sindrome de Noonan', 'Sustitucion', 'Cambio de nucleotidos en el gen PTPN11'),
('Acondroplasia', 'Sustitucion', 'Cambio puntual en el gen FGFR3'),
('Enfermedad de Gaucher', 'Sustitucion', 'Cambio de nucleotidos en el gen GBA1'),
('Sindrome de Rett', 'Sustitucion', 'Alteracion de la secuencia del gen MECP2'),
('Ataxia de Friedreich', 'Expansion', 'Aumento de repeticiones GAA en el gen FXN'),
('Hemocromatosis hereditaria', 'Sustitucion', 'Cambio de nucleotidos en el gen HFE'),
('Sindrome de Li-Fraumeni', 'Mutacion sin sentido', 'Aparicion de un codon de parada en TP53'),
('Enfermedad de Peutz-Jeghers', 'Delecion', 'Perdida de nucleotidos en el gen STK11'),
('Sindrome de Waardenburg', 'Sustitucion', 'Cambio de nucleotidos en un gen relacionado con la pigmentacion'),
('Osteogenesis imperfecta', 'Sustitucion', 'Alteracion de la secuencia del gen COL1A1'),
('Sindrome de Apert', 'Sustitucion', 'Mutacion puntual en el gen FGFR2'),
('Enfermedad de Menkes', 'Delecion', 'Perdida de material genetico en el gen ATP7A'),
('Sindrome de Wiskott-Aldrich', 'Insercion', 'Incorporacion de nucleotidos en el gen WAS'),
('Hiperplasia suprarrenal congenita', 'Delecion', 'Perdida de material genetico en el gen CYP21A2'),
('Sindrome de Ehlers-Danlos', 'Sustitucion', 'Cambio de nucleotidos en genes relacionados con el colageno');
 ")
```

```
## [1] 40
```
Mostramos la referencia

``` r
dbGetQuery(con,"
         SELECT * FROM tipo_mutacion; ")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["patologia"],"name":[1],"type":["chr"],"align":["left"]},{"label":["nombre_mutacion"],"name":[2],"type":["chr"],"align":["left"]},{"label":["descripcion_nombre_mutacion"],"name":[3],"type":["chr"],"align":["left"]}],"data":[{"1":"Fibrosis quistica","2":"Delecion","3":"Perdida de tres nucleotidos en el gen CFTR"},{"1":"Anemia falciforme","2":"Sustitucion","3":"Cambio de un nucleotido que provoca la sustitucion de glutamico por valina"},{"1":"Hemofilia A","2":"Inversion","3":"Inversion de un fragmento del gen F8"},{"1":"Enfermedad de Huntington","2":"Expansion","3":"Aumento del numero de repeticiones CAG"},{"1":"Distrofia muscular","2":"Delecion","3":"Perdida de fragmentos del gen DMD"},{"1":"Fenilcetonuria","2":"Sustitucion","3":"Cambio de un nucleotido en el gen PAH"},{"1":"Talasemia","2":"Delecion","3":"Perdida de material genetico relacionado con la hemoglobina"},{"1":"Albinismo","2":"Sustitucion","3":"Cambio de nucleotidos que altera la actividad de la tirosinasa"},{"1":"Sindrome de Marfan","2":"Sustitucion","3":"Cambio de un nucleotido en el gen FBN1"},{"1":"Atrofia muscular espinal","2":"Delecion","3":"Perdida de una copia funcional del gen SMN1"},{"1":"Daltonismo","2":"Sustitucion","3":"Cambio en la secuencia del gen de las opsinas"},{"1":"Hipertricosis auricular","2":"Herencia ligada al Y","3":"Alteracion hereditaria asociada al cromosoma Y"},{"1":"Sindrome de Down","2":"Trisomia","3":"Presencia de una copia adicional del cromosoma 21"},{"1":"Sindrome de Edwards","2":"Trisomia","3":"Presencia de una copia adicional del cromosoma 18"},{"1":"Sindrome de Patau","2":"Trisomia","3":"Presencia de una copia adicional del cromosoma 13"},{"1":"Sindrome de Turner","2":"Monosomia","3":"Ausencia total o parcial de un cromosoma X"},{"1":"Sindrome de Klinefelter","2":"Aneuploidia","3":"Presencia de un cromosoma X adicional"},{"1":"Ictiosis ligada al X","2":"Delecion","3":"Perdida de material genetico en el gen STS"},{"1":"Deficiencia de G6PD","2":"Sustitucion","3":"Cambio de nucleotidos en el gen G6PD"},{"1":"Neurofibromatosis tipo 1","2":"Mutacion sin sentido","3":"Aparicion de un codon de parada prematuro"},{"1":"Enfermedad de Tay-Sachs","2":"Insercion","3":"Incorporacion de nucleotidos en el gen HEXA"},{"1":"Enfermedad de Wilson","2":"Sustitucion","3":"Cambio de nucleotidos en el gen ATP7B"},{"1":"Retinoblastoma","2":"Delecion","3":"Perdida de una region del gen RB1"},{"1":"Poliquistosis renal","2":"Mutacion sin sentido","3":"Generacion de una señal de parada prematura en PKD1"},{"1":"Sindrome de Angelman","2":"Delecion","3":"Perdida de una region del cromosoma 15"},{"1":"Sindrome de Noonan","2":"Sustitucion","3":"Cambio de nucleotidos en el gen PTPN11"},{"1":"Acondroplasia","2":"Sustitucion","3":"Cambio puntual en el gen FGFR3"},{"1":"Enfermedad de Gaucher","2":"Sustitucion","3":"Cambio de nucleotidos en el gen GBA1"},{"1":"Sindrome de Rett","2":"Sustitucion","3":"Alteracion de la secuencia del gen MECP2"},{"1":"Ataxia de Friedreich","2":"Expansion","3":"Aumento de repeticiones GAA en el gen FXN"},{"1":"Hemocromatosis hereditaria","2":"Sustitucion","3":"Cambio de nucleotidos en el gen HFE"},{"1":"Sindrome de Li-Fraumeni","2":"Mutacion sin sentido","3":"Aparicion de un codon de parada en TP53"},{"1":"Enfermedad de Peutz-Jeghers","2":"Delecion","3":"Perdida de nucleotidos en el gen STK11"},{"1":"Sindrome de Waardenburg","2":"Sustitucion","3":"Cambio de nucleotidos en un gen relacionado con la pigmentacion"},{"1":"Osteogenesis imperfecta","2":"Sustitucion","3":"Alteracion de la secuencia del gen COL1A1"},{"1":"Sindrome de Apert","2":"Sustitucion","3":"Mutacion puntual en el gen FGFR2"},{"1":"Enfermedad de Menkes","2":"Delecion","3":"Perdida de material genetico en el gen ATP7A"},{"1":"Sindrome de Wiskott-Aldrich","2":"Insercion","3":"Incorporacion de nucleotidos en el gen WAS"},{"1":"Hiperplasia suprarrenal congenita","2":"Delecion","3":"Perdida de material genetico en el gen CYP21A2"},{"1":"Sindrome de Ehlers-Danlos","2":"Sustitucion","3":"Cambio de nucleotidos en genes relacionados con el colageno"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>



``` r
install.packages("ReDaMoR")
```


``` r
library(ReDaMoR)

library(ReDaMoR)

# --- Funciones auxiliares ---
campos <- function(name, type, nullable, unique = rep(FALSE, length(name))) {
  data.frame(
    name     = name,
    type     = type,
    nullable = nullable,
    unique   = unique,
    comment  = rep(NA_character_, length(name)),
    stringsAsFactors = FALSE
  )
}

# tmin = 1 -> la FK es obligatoria (NOT NULL); tmin = 0 -> puede ser NULL
# fmax = -1 -> un registro padre puede tener muchos hijos; fmax = 1 -> como máximo uno (1:1)
fk <- function(refTable, from, to, tmin = 1L, fmax = -1L) {
  list(
    refTable    = refTable,
    key         = data.frame(from = from, to = to, stringsAsFactors = FALSE),
    cardinality = c(fmin = 0L, fmax = as.integer(fmax),
                    tmin = as.integer(tmin), tmax = 1L)
  )
}

tabla <- function(nombre, fields, pk, fks = list(), indexes = list(),
                  x = 0, y = 0, color = "#3498db") {
  RelTableModel(list(
    tableName   = nombre,
    fields      = fields,
    primaryKey  = pk,
    foreignKeys = fks,
    indexes     = indexes,
    display     = list(x = x, y = y, color = color, comment = "")
  ))
}

# --- Tablas ---

t_cromosomas <- tabla(
  "cromosomas",
  campos("cromosoma", "character", FALSE, TRUE),
  pk = "cromosoma", x = 300, y = 0, color = "#8e44ad"
)

t_codones <- tabla(
  "codones",
  campos(c("abreviatura", "nombre"),
         c("character", "character"),
         c(FALSE, FALSE),
         c(TRUE, TRUE)),                     # nombre es UNIQUE
  pk = "abreviatura", x = 0, y = 450, color = "#e67e22"
)

t_cadena <- tabla(
  "cadena_arn",
  campos(c("primer_nucleotido", "segundo_nucleotido", "tercer_nucleotido",
           "arn", "aminoacido", "es_inicio"),
         c("character", "character", "character",
           "character", "character", "logical"),
         c(FALSE, FALSE, FALSE, FALSE, TRUE, FALSE),   # aminoacido admite NULL (codones de parada)
         c(FALSE, FALSE, FALSE, TRUE, FALSE, FALSE)),
  pk  = "arn",
  fks = list(fk("codones", "aminoacido", "abreviatura", tmin = 0L)),
  x = 0, y = 700, color = "#e67e22"
)

t_enfermedades <- tabla(
  "enfermedades",
  campos(c("patologia", "cromosoma_afectado", "numero_mutaciones"),
         c("character", "character", "integer"),
         c(FALSE, FALSE, FALSE),
         c(TRUE, FALSE, FALSE)),
  pk  = "patologia",
  fks = list(fk("cromosomas", "cromosoma_afectado", "cromosoma")),
  x = 300, y = 250
)

t_tipo <- tabla(
  "tipo_mutacion",
  campos(c("patologia", "nombre_mutacion", "descripcion_nombre_mutacion"),
         rep("character", 3),
         c(FALSE, FALSE, TRUE),
         c(TRUE, FALSE, FALSE)),
  pk  = "patologia",
  fks = list(fk("enfermedades", "patologia", "patologia", fmax = 1L)),  # relación 1:1
  x = 600, y = 250
)

t_mutaciones <- tabla(
  "mutaciones",
  campos(c("id", "patologia", "aminoacido_afectado"),
         c("integer", "character", "character"),
         c(FALSE, FALSE, FALSE),
         c(TRUE, FALSE, FALSE)),
  pk  = "id",
  fks = list(fk("enfermedades", "patologia", "patologia"),
             fk("codones", "aminoacido_afectado", "abreviatura")),
  indexes = list(list(fields = c("patologia", "aminoacido_afectado"),
                      unique = TRUE)),     # UNIQUE (patologia, aminoacido_afectado)
  x = 300, y = 450
)

t_genes <- tabla(
  "genes",
  campos(c("id_gen", "nombre_gen", "cromosoma"),
         c("integer", "character", "character"),
         c(FALSE, FALSE, FALSE),
         c(TRUE, TRUE, FALSE)),            # nombre_gen es UNIQUE
  pk  = "id_gen",
  fks = list(fk("cromosomas", "cromosoma", "cromosoma")),
  x = 600, y = 0, color = "#27ae60"
)

# --- Modelo y diagrama ---
modelo <- RelDataModel(list(t_cromosomas, t_codones, t_cadena, t_enfermedades,
                            t_tipo, t_mutaciones, t_genes))

plot(modelo)
```

```{=html}
<div class="visNetwork html-widget html-fill-item" id="htmlwidget-df0291be4ec5d21f6caa" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-df0291be4ec5d21f6caa">{"x":{"nodes":{"tableName":["cromosomas","codones","cadena_arn","enfermedades","tipo_mutacion","mutaciones","genes"],"label":["<b>cromosomas<\/b>\n    - <b>*cromosoma<\/b> {character}","<b>codones<\/b>\n    - <b>*abreviatura<\/b> {character}\n    - *nombre {character}","<b>cadena_arn<\/b>\n    - primer_nucleotido {character}\n    - segundo_nucleotido {character}\n    - tercer_nucleotido {character}\n    - <b>*arn<\/b> {character}\n    - (aminoacido {character})\n    - es_inicio {logical}","<b>enfermedades<\/b>\n    - <b>*patologia<\/b> {character}\n    - cromosoma_afectado {character}\n    - numero_mutaciones {integer}","<b>tipo_mutacion<\/b>\n    - <b>*patologia<\/b> {character}\n    - nombre_mutacion {character}\n    - (descripcion_nombre_mutacion {character})","<b>mutaciones<\/b>\n    - <b>*id<\/b> {integer}\n    - patologia {character<b> - uidx.1-1<\/b>}\n    - aminoacido_afectado {character<b> - uidx.1-2<\/b>}","<b>genes<\/b>\n    - <b>*id_gen<\/b> {integer}\n    - *nombre_gen {character}\n    - cromosoma {character}"],"title":["<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">cromosomas<\/strong> ()<\/p> <ul> <li><strong>cromosoma<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">codones<\/strong> ()<\/p> <ul> <li><strong>abreviatura<\/strong><\/li> <li><strong>nombre<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">cadena_arn<\/strong> ()<\/p> <ul> <li><strong>primer_nucleotido<\/strong><\/li> <li><strong>segundo_nucleotido<\/strong><\/li> <li><strong>tercer_nucleotido<\/strong><\/li> <li><strong>arn<\/strong><\/li> <li><strong>aminoacido<\/strong><\/li> <li><strong>es_inicio<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">enfermedades<\/strong> ()<\/p> <ul> <li><strong>patologia<\/strong><\/li> <li><strong>cromosoma_afectado<\/strong><\/li> <li><strong>numero_mutaciones<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">tipo_mutacion<\/strong> ()<\/p> <ul> <li><strong>patologia<\/strong><\/li> <li><strong>nombre_mutacion<\/strong><\/li> <li><strong>descripcion_nombre_mutacion<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">mutaciones<\/strong> ()<\/p> <ul> <li><strong>id<\/strong><\/li> <li><strong>patologia<\/strong><\/li> <li><strong>aminoacido_afectado<\/strong><\/li> <\/ul><\/div>","<div style=\"max-width:400px; max-height:300px;overflow-y:auto; overflow-wrap:break-word;word-break:break-word; white-space:normal;\"><p><strong style=\"text-decoration:underline;\">genes<\/strong> ()<\/p> <ul> <li><strong>id_gen<\/strong><\/li> <li><strong>nombre_gen<\/strong><\/li> <li><strong>cromosoma<\/strong><\/li> <\/ul><\/div>"],"shape":["box","box","box","box","box","box","box"],"font.multi":[true,true,true,true,true,true,true],"font.align":["left","left","left","left","left","left","left"],"x":[300,0,0,300,600,300,600],"y":[0,450,700,250,250,450,0],"color.background":["#8e44ad","#e67e22","#e67e22","#3498db","#3498db","#3498db","#27ae60"],"color.border":["black","black","black","black","black","black","black"],"color.highlight.border":["orange","orange","orange","orange","orange","orange","orange"],"color.highlight.background":["#8e44ad","#e67e22","#e67e22","#3498db","#3498db","#3498db","#27ae60"],"id":["cromosomas","codones","cadena_arn","enfermedades","tipo_mutacion","mutaciones","genes"]},"edges":{"id":["cadena_arn->codones: aminoacido->abreviatura","enfermedades->cromosomas: cromosoma_afectado->cromosoma","tipo_mutacion->enfermedades: patologia->patologia","mutaciones->enfermedades: patologia->patologia","mutaciones->codones: aminoacido_afectado->abreviatura","genes->cromosomas: cromosoma->cromosoma"],"to":["codones","cromosomas","enfermedades","enfermedades","codones","cromosomas"],"title":["<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">cadena_arn<br>(0..n)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">codones<br>(0..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">aminoacido<\/td><td style=\"border: 1px solid black; padding:1px;\">abreviatura<\/td><\/tr><\/table>","<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">enfermedades<br>(0..n)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">cromosomas<br>(1..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">cromosoma_afectado<\/td><td style=\"border: 1px solid black; padding:1px;\">cromosoma<\/td><\/tr><\/table>","<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">tipo_mutacion<br>(0..1)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">enfermedades<br>(1..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">patologia<\/td><td style=\"border: 1px solid black; padding:1px;\">patologia<\/td><\/tr><\/table>","<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">mutaciones<br>(0..n)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">enfermedades<br>(1..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">patologia<\/td><td style=\"border: 1px solid black; padding:1px;\">patologia<\/td><\/tr><\/table>","<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">mutaciones<br>(0..n)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">codones<br>(1..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">aminoacido_afectado<\/td><td style=\"border: 1px solid black; padding:1px;\">abreviatura<\/td><\/tr><\/table>","<table style=\"border: 1px solid black; padding:1px;\"><tr style=\"border: 1px solid black; padding:1px;\"><th style=\"border: 1px solid black; padding:1px;text-align:center;\">genes<br>(0..n)<\/th><th style=\"border: 1px solid black; padding:1px;text-align:center;\">cromosomas<br>(1..1)<\/th><\/tr><tr style=\"border: 1px solid black; padding:1px;\"><td style=\"border: 1px solid black; padding:1px;\">cromosoma<\/td><td style=\"border: 1px solid black; padding:1px;\">cromosoma<\/td><\/tr><\/table>"],"ff":["aminoacido","cromosoma_afectado","patologia","patologia","aminoacido_afectado","cromosoma"],"tf":["abreviatura","cromosoma","patologia","patologia","abreviatura","cromosoma"],"from":["cadena_arn","enfermedades","tipo_mutacion","mutaciones","mutaciones","genes"],"arrows":["to","to","to","to","to","to"],"font.align":["bottom","bottom","bottom","bottom","bottom","bottom"],"smooth.type":["curvedCCW","curvedCCW","curvedCCW","curvedCCW","curvedCCW","curvedCCW"],"smooth.roundness":[-0,0,0,0,0,0],"selfReferenceSize":[30,30,30,30,30,30],"uef":["cadena_arn","cromosomas","enfermedades","enfermedades","codones","cromosomas"],"uet":["codones","enfermedades","tipo_mutacion","mutaciones","mutaciones","genes"],"ue":["cadena_arn<->codones","cromosomas<->enfermedades","enfermedades<->tipo_mutacion","enfermedades<->mutaciones","codones<->mutaciones","cromosomas<->genes"],"color.color":["black","black","black","black","black","black"],"color.highlight":["orange","orange","orange","orange","orange","orange"]},"nodesToDataframe":true,"edgesToDataframe":true,"options":{"width":"100%","height":"100%","nodes":{"shape":"dot","borderWidth":2,"labelHighlightBold":false},"manipulation":{"enabled":false},"edges":{"width":2,"selectionWidth":2},"interaction":{"multiselect":true,"zoomSpeed":1},"layout":{"randomSeed":2},"physics":{"enabled":false}},"groups":null,"width":null,"height":null,"idselection":{"enabled":false},"byselection":{"enabled":false},"main":null,"submain":null,"footer":null,"background":"rgba(0, 0, 0, 0)","tooltipStay":300,"tooltipStyle":"position: fixed;visibility:hidden;padding: 5px;white-space: nowrap;font-family: verdana;font-size:14px;font-color:#000000;background-color: #f5f4ed;-moz-border-radius: 3px;-webkit-border-radius: 3px;border-radius: 3px;border: 1px solid #808074;box-shadow: 3px 3px 10px rgba(0, 0, 0, 0.2);"},"evals":[],"jsHooks":[]}</script>
```

## PREGUNTAS
Recordemos las referencias ya creadas

``` r
# Crear tabla 'Cadena_ARN'
dbGetQuery(con, "
  SELECT table_name as índice_de_referencias
  FROM information_schema.tables
  WHERE table_schema = 'public'
    AND table_type = 'BASE TABLE';
")
```

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["índice_de_referencias"],"name":[1],"type":["chr"],"align":["left"]}],"data":[{"1":"tipo_mutacion"},{"1":"codones"},{"1":"cadena_arn"},{"1":"cromosomas"},{"1":"enfermedades"},{"1":"mutaciones"},{"1":"genes"}],"options":{"columns":{"min":{},"max":[10]},"rows":{"min":[10],"max":[10]},"pages":{}}}
  </script>
</div>

**Índice** lo hemos creado a partir del information_schema que crea Postgres que contiene los datos sobre la base de datos, más especifico las tablas donde son publicas y ademas son tablas reales y no de tipo view.

Recordemos las restricciones creadas:

``` sql
SELECT conrelid::regclass::text AS tabla,
       conname                  AS restriccion,
       CASE contype WHEN 'p' THEN 'PRIMARY KEY'
                    WHEN 'f' THEN 'FOREIGN KEY'
                    WHEN 'u' THEN 'UNIQUE'
                    WHEN 'c' THEN 'CHECK' END AS tipo,
       pg_get_constraintdef(oid) AS definicion
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace
  AND contype IN ('p', 'f', 'u', 'c')
ORDER BY conrelid::regclass::text, contype, conname;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|tabla        |restriccion           |tipo        |definicion                                                                                                                                                                                                                                                                           |
|:------------|:---------------------|:-----------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|cadena_arn   |ck_arn_inicio         |CHECK       |CHECK (((NOT es_inicio) OR (aminoacido IS NOT NULL)))                                                                                                                                                                                                                                |
|cadena_arn   |ck_arn_nucleotidos    |CHECK       |CHECK (((primer_nucleotido = ANY (ARRAY['A'::bpchar, 'C'::bpchar, 'G'::bpchar, 'U'::bpchar])) AND (segundo_nucleotido = ANY (ARRAY['A'::bpchar, 'C'::bpchar, 'G'::bpchar, 'U'::bpchar])) AND (tercer_nucleotido = ANY (ARRAY['A'::bpchar, 'C'::bpchar, 'G'::bpchar, 'U'::bpchar])))) |
|cadena_arn   |fk_arn_aminoacido     |FOREIGN KEY |FOREIGN KEY (aminoacido) REFERENCES codones(abreviatura) ON UPDATE CASCADE ON DELETE RESTRICT                                                                                                                                                                                        |
|cadena_arn   |cadena_arn_pkey       |PRIMARY KEY |PRIMARY KEY (arn)                                                                                                                                                                                                                                                                    |
|codones      |codones_pkey          |PRIMARY KEY |PRIMARY KEY (abreviatura)                                                                                                                                                                                                                                                            |
|codones      |codones_nombre_key    |UNIQUE      |UNIQUE (nombre)                                                                                                                                                                                                                                                                      |
|cromosomas   |ck_cromosoma_valido   |CHECK       |CHECK (((cromosoma)::text ~ '^([1-9]&#124;1[0-9]&#124;2[0-2]&#124;X&#124;Y)$'::text))                                                                                                                                                                                                |
|cromosomas   |cromosomas_pkey       |PRIMARY KEY |PRIMARY KEY (cromosoma)                                                                                                                                                                                                                                                              |
|enfermedades |ck_enf_num_mutaciones |CHECK       |CHECK ((numero_mutaciones >= 0))                                                                                                                                                                                                                                                     |
|enfermedades |fk_enf_cromosoma      |FOREIGN KEY |FOREIGN KEY (cromosoma_afectado) REFERENCES cromosomas(cromosoma) ON UPDATE CASCADE ON DELETE RESTRICT                                                                                                                                                                               |

</div>

### Pregunta 1

#### 1.  ¿Cuál es el número total de mutaciones por cada cromosoma afectado, ordenado de mayor a menor?


``` sql
SELECT cromosoma_Afectado AS cromosoma,
       COUNT(patologia) AS numero_patologias,
       COALESCE(SUM(numero_Mutaciones), 0) AS total_mutaciones

FROM enfermedades
GROUP BY cromosoma_Afectado
ORDER BY total_mutaciones DESC;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|cromosoma | numero_patologias| total_mutaciones|
|:---------|-----------------:|----------------:|
|X         |                15|             2875|
|7         |                 2|             1625|
|11        |                 3|              950|
|17        |                 3|              705|
|21        |                 2|              560|
|6         |                 2|              490|
|13        |                 3|              445|
|15        |                 4|              400|
|9         |                 2|              365|
|2         |                 2|              325|

</div>

### Pregunta 2

#### 2. ¿Qué patologías tienen un mínimo de 48 mutaciones y cuantas proteínas llega a afectar? 

Ordenado por el número de mutaciones que tiene cada enfermedad.

``` sql
SELECT e.patologia,
       e.numero_Mutaciones,
       COUNT(m.aminoacido_afectado) AS num_proteinas_afectadas
FROM enfermedades e
RIGHT JOIN mutaciones m ON m.patologia = e.patologia
AND e.numero_Mutaciones >= 48
GROUP BY e.patologia, e.numero_Mutaciones
ORDER BY e.numero_Mutaciones DESC;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|patologia                | numero_mutaciones| num_proteinas_afectadas|
|:------------------------|-----------------:|-----------------------:|
|NA                       |                NA|                       5|
|Fibrosis quistica        |              1500|                       3|
|Hemofilia A              |               900|                       4|
|Talasemia                |               450|                       3|
|Anemia falciforme        |               320|                       4|
|Neurofibromatosis tipo 1 |               280|                       1|
|Atrofia muscular espinal |               275|                       4|
|Sindrome de Down         |               250|                       1|
|Acondroplasia            |               230|                       3|
|Retinoblastoma           |               220|                       1|

</div>

Ordenada por el número de proteínas afectadas

``` sql
SELECT e.patologia,
       e.numero_Mutaciones,
       COUNT(m.aminoacido_afectado) AS num_proteinas_afectadas
FROM enfermedades e
LEFT JOIN mutaciones m ON m.patologia = e.patologia
AND e.numero_Mutaciones >= 48
GROUP BY e.patologia, e.numero_Mutaciones
ORDER BY COUNT(m.aminoacido_afectado) DESC;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|patologia                | numero_mutaciones| num_proteinas_afectadas|
|:------------------------|-----------------:|-----------------------:|
|Enfermedad de Wilson     |               130|                       4|
|Anemia falciforme        |               320|                       4|
|Fenilcetonuria           |               120|                       4|
|Atrofia muscular espinal |               275|                       4|
|Sindrome de Marfan       |                95|                       4|
|Albinismo                |               180|                       4|
|Hemofilia A              |               900|                       4|
|Talasemia                |               450|                       3|
|Distrofia muscular       |               210|                       3|
|Daltonismo               |                80|                       3|

</div>
### Pregunta 3

#### 3.  ¿Qué tipo de mutación en más frecuente?

``` sql
SELECT nombre_mutacion,
       COUNT(*) AS numero_patologias
FROM tipo_mutacion
GROUP BY nombre_mutacion
ORDER BY numero_patologias DESC;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|nombre_mutacion      | numero_patologias|
|:--------------------|-----------------:|
|Sustitucion          |                16|
|Delecion             |                10|
|Mutacion sin sentido |                 3|
|Trisomia             |                 3|
|Insercion            |                 2|
|Expansion            |                 2|
|Herencia ligada al Y |                 1|
|Monosomia            |                 1|
|Inversion            |                 1|
|Aneuploidia          |                 1|

</div>

### Pregunta 4

#### 4. ¿Qué aminoácido está codificado por más de un codón?

``` sql
SELECT c.abreviatura,
        c.nombre AS aminoacido,
        COUNT (*) AS numero_codones
FROM cadena_arn a
JOIN codones c ON c.abreviatura = a.aminoacido
GROUP BY c.abreviatura, c.nombre
ORDER BY numero_codones DESC;
```


<div class="knitsql-table">


Table: Displaying records 1 - 10

|abreviatura |aminoacido      | numero_codones|
|:-----------|:---------------|--------------:|
|Ser         |Serina          |              6|
|Arg         |Arginina        |              6|
|Leu         |Leucina         |              6|
|Pro         |Prolina         |              4|
|Val         |Valina          |              4|
|Thr         |Treonina        |              4|
|Gly         |Glicina         |              4|
|Ala         |Alanina         |              4|
|Ile         |Isoleucina      |              3|
|Glu         |Ácido glutámico |              2|

</div>



# Finalizando el documento

Para finalizar el documento (y no entorpecer con las prácticas), es necesario crear un código que nos permita **borrar todas las tablas creadas**.


``` r
# Obtener la lista de todas las tablas en la base de datos
tables <- dbListTables(con)
print(tables)
```

```
## [1] "cadena_arn"    "codones"       "cromosomas"    "enfermedades" 
## [5] "genes"         "mutaciones"    "tipo_mutacion"
```

``` r
# Borrar todas las tablas
for (table in tables) {
  dbExecute(con, paste0("DROP TABLE IF EXISTS ", table, " CASCADE;"))
}

# Verificar que no queden tablas
tables_after <- dbListTables(con)
print(tables_after)
```

```
## character(0)
```

Finalmente, desconectamos la base de datos local.


``` r
# Cerrar la conexión
dbDisconnect(con)
```
