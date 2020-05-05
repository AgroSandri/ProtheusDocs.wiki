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

Texto e links

