**No geral:** Basta entrar qualquer comando listado abaixo e seguir as instruções na linha de comando do CAD.

_Para novidades da última versão, ver [Novidades](https://github.com/IgorEliezer/ArcDraft/wiki#novidades)._

## Lista de comandos do ArcDraft
:bulb: _Clique nos comandos para pular para detalhes de cada um._

**ArcDraft versão 0.2.1:**
* [[?A - Ajuda e lista de comandos do ArcDraft|Manual#a---ajuda-e-lista-de-comandos-do-arcdraft]]
* [[ACONFIG - Configuração básica do ArcDraft|Manual#aconfig---configuração-básica-do-arcdraft]]
* [[AE - Alinhar texto e bloco sem atributo|Manual#ae---alinhar-texto-e-bloco-sem-atributo]]
* [[AN - Achar nível a partir de duas cotas de nível|Manual#an---achar-nível-a-partir-de-duas-cotas-de-nível]]
* [[BB - Quebra no ponto|Manual#bb---quebra-no-ponto]]
* [[CUR - Definir camada corrente por seleção|Manual#cur---definir-camada-layer-corrente-por-seleção]]
* [[EVP - Escala de Viewport|Manual#evp---escala-de-viewport]]
* [[ICO - Inserir coordenadas X e Y|Manual#ico---inserir-coordenadas-x-e-y]]
* [[II - Inserir inclinação|Manual#ii---inserir-inclinação]]
* [[LBL - Listar blocos de uma seleção|Manual#lbl---listar-blocos-de-uma-seleção]]
* [[LLA - Listar camadas de uma seleção|Manual#lla---listar-camadas-de-uma-seleção]]
* [[NLA - Criar camada|Manual#nla---criar-camada]]
* [[NOTA - Nota com chamada|Manual#nota---nota-com-chamada]]
* [[NS - Numerador sequencial|Manual#ns---numerador-sequencial]]
* [[OSP - OSNAP pré-definido/recomendado|Manual#osp---osnap-pré-definidorecomendado]]
* [[SCM - Scale múltiplo|Manual#scm---scale-múltiplo]]
* [[SOMPL - Somar comprimentos de polilinhas abertas|Manual#sompl---somar-comprimentos-de-polilinhas-abertas]] 
* [[SOMT - Somar valores numéricos de textos|Manual#somt---soma-valores-numéricos-de-textos]]
* [[SS - Super save|Manual#ss---super-save]]
* [[TT - Transferir textos|Manual#tt---transferir-textos]]
* [[UNT - Unir textos|Manual#unt---unir-textos]]
* [[VAA - Obter área|Manual#]]
* [[VA - Obter ângulo de objeto linear|Manual#vaa---obter-área]]
* [[VV - Obter ângulo de vértice|Manual#vv---obter-ângulo-de-vértice]]
* [[VPL - Obter comprimento de polilinha aberta|Manual#vpl---obter-comprimento-de-polilinha-aberta]]


***


## Lista de comandos do ArcDraft com dicas

### ?A - Ajuda e lista de comandos do ArcDraft
* Abre a lista de comandos e a tela de "Sobre" do aplicativo.
* Também mostra a versão do aplicativo, autoria e versão numérica do AutoCAD.

### ACONFIG - Configuração básica do ArcDraft
* Abre a configuração do ArcDraft, possui quatro opções:
  * Escala de trabalho.
  * Altura base de texto.
  * Formato de coordenada: XY (X=123.45;Y=678.90) ou NE (N=678.90;E=123.45).
  * Nota: centralizado ou alinhado.

### AE - Alinhar texto e bloco sem atributo
* Alinha textos e blocos sem atributos com linhas, polilinhas ou qualquer entidade linear.

### AN - Achar nível a partir de duas cotas de nível
* Clique em dois pontos ou selecione duas cotas de nível.
* Clique em pontos intermediários para achar as cotas de níveis intermediárias.

### BB - Quebra no ponto
* Dá um break sem abrir um espaço. Divide linhas num ponto exato que pode ser uma intersecção ou qualquer lugar da linha.
* Não perde a sua configuração do OSNAP.

### CUR - Definir camada (layer) corrente por seleção
* Muda o layer corrente do desenho para o layer da entidade selecionada.

### EVP - Escala de Viewport
* Vá ao Paper Space, selecione um viewport. Escolha uma escala, por exemplo 1:100. O viewport será ajustado para a escala um para cem.

### ICO - Inserir coordenadas X e Y
* Insere um texto com uma linha de chamada das coordenadas x e y do ponto selecionado.

### II - Inserir inclinação
* Clique em dois pontos ou selecione duas cotas de nível.
* O programa calcula a inclinação.

### LBL - Listar blocos de uma seleção
* Lista e conta blocos de uma seleção. Agora possui duas opções:
  * Listar: selecione qualquer parte do desenho, o comando irá listar os blocos da seleção e quantos há de cada um deles. Útil para fazer contagem e orçamentos.
  * Contar de um: irá contar quantos blocos há de um tipo de bloco selecionado dentro de uma seleção ou desenho inteiro (all).

### LLA - Listar camadas de uma seleção
* Lista e conta objetos de uma seleção. Agora possui duas opções:
  * Listar: selecione qualquer parte do desenho, o comando irá listar os layers da seleção e quantos objetos há em cada layer.
  * Contar de um: irá contar quantos objetos há num layer selecionado dentro de uma seleção ou desenho inteiro (all).

### NLA - Criar camada
* Cria camada e já a deixa corrente pronta para usar. Basta digitar um nome e o número da camada.
* Também capaz de mudar a cor de uma camada existente: redigite o nome da camada e uma nova cor.
* A numeração das cores são as mesmas da janela Colors do AutoCAD: 1 = vermelho, 2 = amarelo, 3 = verde, etc...

### NOTA - Nota com chamada
* Insere uma nota com linha de chamada.
* Clique em dois pontos para a linha chamada e digite o texto.
* Configurável pelo comando ACONFIG.

### NS - Numerador sequencial
* Útil para numerar pilares, vigas e degraus de escadas.
* Precisa primeiro de que os textos já estejam no desenho, então vai se clicando neles em ordem.

### OSP - OSNAP pré-definido/recomendado
* O comando muda o OSNAP para os pontos mais úteis: endpoint, midpoint, center, intersection, perpendicular e nearest.
* Útil para recuperar o OSNAP desconfigurado.
  * **Futuro:** será possíve configurar os pontos de sua preferência para serem recuperados.

### SCM - Scale múltiplo
* Defina um fator de escala. A partir daqui, a cada seleção e um clique será aplicada o Scale definido.

### SOMPL - Somar comprimentos de polilinhas abertas
* O comando dá o comprimento total das polilinhas selecionadas e dá uma opção para inserir o texto com o total no desenho.

### SOMT - Soma valores numéricos de textos
* Usa os textos do desenho para fazer somas. Útil se você tem que somar tabelas no desenho.
* O comando suporta qualquer TEXT que começa com algoritmos, sinais de + e -, e ponto decimal. E faz subtração se o texto começa com sinal de menos.
* Usando 123 como exemplo:
  * O comando entende: `123`,  `123.00 m²`, `-123 unidades`, `+100`, `100qualquertextoaqui` etc.
  * O comando ignora: `qualquertextoaqui123`, `123,00` (vírgula ao invés de ponto), `12qualquertextoaqui3`, e qualquer outro objeto (linha, círculo, etc).

### SS - Super save
* O comando limpa o desenho (PURGE ALL) removendo da memória qualquer elemento não usado (layers, blocks, estilos de dimensões etc), dá zoom extents, coloca o layer 0 como corrente, e salva.

### TT - Transferir textos
* Ele copia o texto de um lugar e transfere para outro sem apagar o original.
* Útil para transferir dados de um carimbo para o outro.

### UNT - Unir textos
* Une dois ou mais textos em um.
* Não apaga os textos originais.

### VAA - Obter área
* Clique em qualquer objeto com área, o comando te dá a área.
* Também te permite inserir um texto da área.

### VA - Obter ângulo de objeto linear
* Clique em qualquer objeto linear, o comando te dá o ângulo nas duas direções (ré e vante).
* Também te permite inserir um texto dos ângulos.

### VV - Obter ângulo de vértice
* Clique em dois objetos lineares, o comando te dá o ângulo de abertura no vértice (na intersecção das duas linhas), ângulo interno e externo.
* Também te permite inserir um texto dos ângulos.

### VPL - Obter comprimento de polilinha aberta
* O comando dá o comprimento da polilinha selecionada e dá uma opção para inserir o comprimento já no ângulo da polilinha.


***

_Para novidades da última versão, ver [Novidades](https://github.com/IgorEliezer/ArcDraft/wiki#novidades)._