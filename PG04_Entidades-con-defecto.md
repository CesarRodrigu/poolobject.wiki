En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Paquete con alta complejidad| Subsistema| com.chess.engine.bitboards| - |#Violaciones>250| SourceMeter    |
|Paquete con mezcla de responsabilidades| Subsistema|com.chess.engine.classic.board| -|#Violaciones>200| SourceMeter  |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Missing Access Modifier| Clase |PlayerMove.java| 50-80 |  N/A |PMD Rule: CommentDefaultAccessModifier |
| Long Variable| Clase | BlackPlayer.java |[28-68](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/BlackPlayer.java)  |       N/A               |       PMD Rule: LongVariable             |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Constructor Calls Overridable Method  | Clase    | Table.java  | [5-37](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/Table.java)     |N/A| PMD Rule: ConstructorCallsOverridableMethod |
|Constructor Calls Overridable Method  | Clase    | JComponent.java (uso indirecto) |   -   | N/A |PMD Rule: ConstructorCallsOverridableMethod|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

| C1                   | C2    | C3            | C4                                                                                                                | C5                           | C6              |
|----------------------|-------|---------------|-------------------------------------------------------------------------------------------------------------------|------------------------------|-----------------|
| Duplicated Code      | Clase | Bishop.java   | [40-83](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Bishop.java)  | VG, LC                       | PMD             |
| Duplicated Code      | Clase | Queen.java    | [39-82](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Queen.java)   | VG, LC                       | PMD             |
| Duplicated Code      | Clase | Rook.java     | [37-80](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Rook.java)    | VG, LC                       | PMD             |
| Internal Duplication | Clase | BitBoard.java | [1075-1169](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java) | No proporcionados por InCode | Revisión manual |
|                      |       |               |                                                                                                                   |                              |                 |                     |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|High Cyclomatic Complexity| Metodo| Table.assignTileColor() | [776](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/Table.java) | Cyclomatic Complexity > 10 | PMD Rule: CyclomaticComplexity |
|Collapsible If Statements | Clase |  BlackPlayer.java  | [30-65](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/BlackPlayer.java)   | N/A       | PMD Rule: CollapsibleIfStatements                    |
|Switch Statements  | Clase  |  ChessBitSet.java          | [47-53](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/ChessBitSet.java)         |  N/A          | PMD Rule: AvoidLiteralsInIfCondition                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Class | Clase     | MoveTransition.java   |  [5-37](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/MoveTransition.java)      |  WMC, LCOM, NOA  |   Incode                 |
| Data Clumps| Clase     | Move.java  | [364-374](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)         | NP                       |  Incode                   |
| Data Clumps| Clase     | Move.java  | [427-435](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)         | NP                        | Incode                   |
| Data Clumps| Clase     | Move.java  | [459-467](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)         | NP                        | Incode                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Too Many Methods| Clase | MoveUtils.java|  [5-777](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/MoveUtils.java) |NOC>20|PMD Rule: TooManyMethods|
|Message Chains| Clase| Table.java |  [414](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/Table.java) | N/A|PMD Rule: LawOfDemeter|
|Message Chains    | Clase    |   BlackPlayer.java  | [35-70](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/BlackPlayer.java)|    N/A  | PMD Rule: LawOfDemeter |
|Message Chains| Clase| Alliance.java | [34-103](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/Alliance.java) | N/A|PMD Rule: LawOfDemeter|

**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Avoid Instantiating Objects in Loops |Metodo |Table.updateBoard() | [450-470](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/Table.java) | N/A | PMD Rule: AvoidInstantiatingObjectsInLoops|
| Catching Generic Exception | Metodo | Move.play() | [500-520](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java) | N/A | PMD Rule: AvoidCatchingGenericException|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Missing SerialVersionUID|  Clase| BoardUtils.java | [5-100](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/BoardUtils.java) | N/A|PMD Rule: MissingSerialVersionUID|
| Missing SerialVersionUID| Clase| ChessBitSet.java|[1-5](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/ChessBitSet.java)          |  N/A   | PMD Rule: MissingSerialVersionUID                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

| C1                   | C2     | C3                                  | C4      | C5  | C6                      |
|----------------------|--------|-------------------------------------|---------|-----|-------------------------|
| System Println Usage | Método | Table.printDebugInfo()              | [150-165](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/Table.java) | N/A | PMD Rule: SystemPrintln |
| Data Clumps          | Método | CastleMode.CastleMove               | [364-369](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java) | N/A | Revisión manual         |
| Data Clumps          | Método | KingSideCastle.KingSideCastleMove   | [427-432](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java) | N/A | Revisión manual         |
| Data Clumps          | Método | QueenSideCastle.QueenSideCastleMove | [459-464](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java) | N/A | Revisión manual         |
|                      |        |                                     |         |     |                         |
|                      |        |                                     |         |     |                         |