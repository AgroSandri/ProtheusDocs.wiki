## Sumário

* [Fluxo Cadastros Protheus](#fluxo-cadastros-protheus)
* [Parâmetros](#parâmetros)
* [Unitizadores, Normas e Estruturas Físicas](#unitizadores-normas-e-estruturas-físicas)
* [Produtos, Complementos e Sequência de Abastecimento](#produtos-complementos-e-sequência-de-abastecimento)
* [Usuários e Funções](#usuários-e-funções)
* [Atividades, Tarefas e Serviços](#atividades-tarefas-e-serviços)

# Fluxo Cadastros Protheus

O fluxo cadastral apresentado abaixo é o mínimo necessário para o correto funcionamento do módulo SIGAWMS com uma operação básica.

![Fluxo Cadastral](./FluxoCadastral.png)

Fonte: [TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=362454656#fluxos_wms-fluxo_cadastral)


# Parâmetros

Parâmetros que precisam ser analisados:

![Parametros 01](./Parametros_01.png)
![Parametros 02](./Parametros_02.png)
![Parametros 03](./Parametros_03.png)

# Unitizadores, Normas e Estruturas Físicas

[![Video explicando os conceitos](https://img.youtube.com/vi/y-7Sou2azXo/1.jpg)](https://www.youtube.com/watch?v=y-7Sou2azXo)

## WMSA010 - Unitizadores ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=370622311))
Cadastro de Unitizadores de Armazenagem

Unitizadores são estruturas que comportam o produto, considerando sua largura,
comprimento, altura, capacidade de carga e quantidade máxima para empilhamento.

## WMSA020 - Normas ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=306850092))

Normas indicam como os produtos devem ser acondicionados nos unitizadores

**Exemplo de Utilização para a seguinte norma definida:**

* Norma = caixas de sabão em pó
* Unitizador = X, tipo palete, medida 2 x 2 metros
* Lastro = 6
* Camadas = 3

    Ou seja, para armazenar caixas de sabão em pó deve-se utilizar o unitizador "X" e dispor as caixas de sabão em pó da seguinte maneira:
	* 6 caixas por andar e 3 andares de altura.

    Este unitizador comporta então; (6 vezes 3) 18 caixas de sabão em pó, de acordo com a norma estabelecida.

## WMSA050 - Estrutura Física ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=370620681))

Cadastro dos tipos de estrutura física existentes para acomodar os unitizadores ou produtos
São compostas por agrupamentos de endereços com tamanhos iguais.

**Observações**:
* Cros Docking - Estrutura para transferência direta do recebimento para a expedição
* Blocado - Área demarcada para acomodar vários pallets
* Box/Doca - Docas de Recebimento/Expedição
* Blocado Fracionado - Caixas abertas dentro da estrutura de blocado


## WMSA040 - ZONAS DE ARMAZENAGEM ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=370614935))

São os setores do depósito, que entendemos hoje como Layouts


## WMSA250 - PRODUTO X ZONA ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=306850159))

A Zona de Armazenagem é associada no complemento do produto. porém, se for necessário que um produto possa ocupar mais de uma zona, deve-se informar neste cadastro.

Sendo assim, os Layouts/Zonas cadastrados não precisam ser limitantes, não sendo necessário cadastrar Layouts "Virtuais" para produtos especiais.


# Produtos, Complementos e Sequência de Abastecimento

## MATA010 - Cadastro de Produtos

Configurações relacionadas ao WMS no cadastro de produtos, Dados complementares e indicadores.

* Controlado pelo WMS
* Rastro (controla lote e/ou validade)
* Armazém padrão
* Zona de Armazenagem
* Tem pulmão
* Serviço padrão para Entrada
* Serviço padrão para movimento interno
* Serviço padrão para saída


## Sequência de Abastecimento (WMSA030 - [TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=306848703))

Define a ordem de abastecimento das estruturas na entrada, podendo ser informado percentual de reabastecimento e % mínimo para apanhe.
Nas operações de apanhe/retirada de produtos, é seguida a mesma ordem, de forma inversa.

**Exemplo de sequência:** Doca > Pulmão > Picking

Neste cadastro teremos que testar várias configurações, e definir quais as mais adequadas para cada tipo de produto.

# Usuários e Funções

## Funções ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=439682638)):

Para o WMS, são utilizadas apenas as descrições das funções. Já estão cadastradas pelo RH, precisamos somente alinhar quais serão associadas a cada usuário.

## Recursos humanos ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=370613588)):

Cada operador deve ter seu próprio usuário cadastrado no sistema, e o mesmo operador pode ser associado a várias funções.

**Observação:**

A ordem das funções indica a prioridade para chamada nas tarefas.

**Exemplo:** Se dois funcionários são Separadores e Conferentes de entrada, porém um deles é primeiro conferente, enquanto o outro é primeiro separador. Quando houver uma tarefa de Conferência, se os dois estiverem ociosos, será chamado o que tem a função de conferente primeiro

## Recursos físicos ([TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=369626785)):

Tratam-se das empilhadeiras, Transpaleiteiras e outros recursos que se queira associar às tarefas do WMS

As informações desse cadastro serão utilizadas na apuração dos custos, para identificar os desvios visando um planejamento para uma solução.

**Observação importante:**
O cadastro das funções será associado nas atividades, sendo assim, quando houver uma atividade ligada a um conferente, somente os recursos destas funções serão acionados.

# Atividades, Tarefas e Serviços

**Atividade:** É a menor divisão do trabalho identificada

**Tarefa:** Conjunto de atividades com o mesmo objetivo

**Serviço:** É o agrupador que irá determinar uma associação entre diferentes tarefas.
Por intermédio do serviço, as operações relacionadas ao movimento de um produto são gerenciadas.

Nem toda atividade precisa ser manualmente executada.

Algumas podem ser gerenciadas automaticamente, desde que represente uma ação (real ou gerencial) dentro do sistema.

Também nem toda atividade manual deve ser detalhadamente executada. É importante quebrar as atividades em unidades que possam ser mensuradas e apontadas, de forma que o benefício gerencial obtido seja maior do que o esforço para apontamento.

**Por exemplo:**

1 - No caso de falta de mercadorias no recebimento, o saldo faltante deve ser transferido para um endereço "FALTA", a baixa do estoque destas mercadorias deve ser feita com uma (nota de devolução?), ou cancelamento da nota de origem e lançamento de uma nota corrigida.
Esta movimentação não ocorre fisicamente no depósito, somente no sistema, então é uma movimentação gerencial, que pode ser automatizada.

2 - A movimentação de apanhe de produtos pode ser dividida em Movimento Vertical e Horizontal. Fisicamente, o movimento vertical pode ser dividido em algo do tipo:

    "Ligar empilhadeira", "Deslocar-se até o endereço", "Subir o Garfo da Empilhadeira", "Encaixar no Pallet", "Retirar o Pallet do Box", "Baixar Garfo", Retirar o Garfo do Pallet".

Esta sequência de passos pode mudar bastante, de acordo com o tipo de pallet e a condição inicial do operador, do recurso, ou do unitizador armazenado.

Porém, pode não ser interessante anotar cada um destes passos, e é custoso demais apontá-los um a um. Sendo assim, gerencialmente podemos apontar apenas o "Movimento Vertical", confiando ao recurso humano a correta adequação da sequência de passos.


## Tarefas Vs Atividades (WMSA080 - [TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=306849294))

Cadastro que determina quais atividades compôem uma tarefa.

Neste cadastro informa-se a ordem de atividades em uma tarefa, os recursos Humanos e Físicos utilizados em cada atividade, e se a mesma deve ser apontada pelo coletor (rádio frequência).

## Serviços Vs Tarefas (WMSA070 - [TDN](https://tdn.totvs.com/pages/releaseview.action?pageId=370612880))

Cadastro que determina os detalhes de cada serviço, quais as tarefas associadas ao mesmo e suas configurações.

Neste cadastro é determinado se o serviço é de entrada, saída ou interno. Se é Manual ou Automático, Se libera o pedido de venda, qual tarefa deve-se executar e qual função deve ser chamada no coletor para executar a tarefa.


**Exemplos de cadastro de serviços:**

<table>
    <thead>
        <tr>
            <th>Serviço</th>
            <th>Tarefa</th>
            <th>Atividade</th>
        </tr>
    </thead>
    <tbody>
    <!-- Serviço 1 -->
        <tr>
            <td rowspan=4>Recebimento de produto sem validade</td>
            <td>Descarga</td>
            <td>Efetuar descarga</td>
        </tr>
        <tr>
            <td rowspan=3>Conferência</td>
            <td>Conferência Cega</td>
        </tr>
        <tr>
            <td>Avaliar Divergências</td>
        </tr>
        <tr>
            <td>Repassar divergências (atividade condicional)</td>
        </tr>
        <!-- Serviço 2 -->
        <tr>
            <td rowspan=6>
                Expedição Volume único unitizado (pallet completo)
            </td>
            <td rowspan=2>
                Apanhe
            </td>
            <td>
                Movimento Vertical (baixar pallet)
            </td>
        </tr>
        <tr>
            <td>
                Movimento horizontal (levar pallet até área de checkout)
            </td>
        </tr>
        <tr>
            <td rowspan=3>
                Checkout
            </td>
            <td>
                Desmontar pallet (se necessário)
            </td>
        </tr>
        <tr>
            <td>
                Etiquetar volumes
            </td>
        </tr>
        <tr>
            <td>
                Movimento Horizontal (levar pallet até a doca ou Stage de consolidação com outros produtos do mesmo pedido)
            </td>
        </tr>
        <tr>
            <td>
                Consolidação
            </td>
            <td>
                Conferência de volumes
            </td>
        </tr>
        <!-- Serviço 03 -->
        <tr>
            <td rowspan=5>
                Expedição com apanhe no picking e montagem de volumes.
            </td>
            <td rowspan=2>
                Apanhe
            </td>
            <td>
                Apanhar produtos no endereço de picking apontando unitizador
            </td>
        </tr>
        <tr>
            <td>
                Movimento Horizontal (Entregar produtos no endereço de checkout)
            </td>
        </tr>
        <tr>
            <td rowspan=3>
                Checkout (Montagem de volumes)
            </td>
            <td>
                Indicar unitizador (volume agrupador/etiqueta de volume)
            </td>
        </tr>
        <tr>
            <td>
                Embalar produtos
            </td>
        </tr>
        <tr>
            <td>
                Movimento Horizontal (levar pallet até a doca ou Stage de consolidação com outros produtos do mesmo pedido)
            </td>
        </tr>
    </tbody>
</table>