**Anotações de Aulas**


_As anotações aqui foram feitas durante aulas de Power BI._ <br>
_Segue uma ordem cronológica de anotações, erros e observações._ <br>
_**Exemplo de cabeçalho para anotação:**_ _**Conteúdo:** [Falano]() **Data:** 00/00/0000_


_**Conteúdo:** [Falano](Duvida de um colega do grupo Ninja do Power BI) **Data:** 30/04/2020_ <br>
_**Obs. do dia:**_ "_O corona tá de mais_" <br>

Momar intens diferente em uma colina de valor referente a uma coluna de descrição. <br>

Tabela Regiao <br>

 **Zona** | **Valor**

**lago**  | 1 <br>
Prado    | 2 <br>
França   | 3 <br>
ona01    | 4 <br>
**Macae**  | 5 <br>


Soma Lagos + Macae = CALCULATE(SUM('Regiao'[Valor]), 'Regiao'[Zona] = "Lagos") + <br>
CALCULATE(SUM('Regiao'[Valor]), 'Regiao'[Zona] = "Macae") + <br>

Resultado = 6



         
