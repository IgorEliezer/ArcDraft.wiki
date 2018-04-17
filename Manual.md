Basta entrar qualquer comando listado abaixo e seguir as instruções na linha de comando do CAD.

## Lista de comandos do ArcDraft com dicas:

### AJ - Abrir a lista de comandos e a tela de "Sobre"
Também mostra a versão do aplicativo, autoria e versão numérica do AutoCAD e processador do seu computador.

### AE - Alinhar texto e bloco sem atributo

### BB - Quebra no ponto (novo)
Dá um break sem abrir um espaço. Divide linhas num ponto exato que pode ser uma intersecção ou qualquer lugar da linha.
Não perde a sua configuração do OSNAP.

### CUR - Definir camada (layer) corrente por seleção

### NLA - Criar camada
Cria camada e já a deixa corrente pronta para usar.
Também capaz de mudar a cor de uma camada existente: redigite o nome da camada e uma nova cor.
A numeração das cores são as mesmas da janela Colors do AutoCAD: 1 = vermelho, 2 = amarelo, 3 = verde, etc...
### NS - Numerador sequencial
Útil para numerar pilares, vigas e degraus de escadas.
Precisa primeiro de que os textos já estejam no desenho, então vai se clicando neles em ordem.

### SOMT - Soma valores numéricos de textos (novo)
Usa os textos do desenho para fazer somas. Útil se você tem que somar tabelas no desenho.
O comando suporta qualquer TEXT que começa com algoritmos, sinais de + e -, e ponto decimal. E faz subtração se o texto começa com sinal de menos.
Usando 123 como exemplo:
O comando entende: 123,  123.00 m², -123 unidades, +100, 100qualquertextoaqui etc.
O comando ignora: qualquertextoaqui123, 123,00 (vírgula ao invés de ponto), 12qualquertextoaqui3, e qualquer outro objeto (linha, círculo, etc).

### SS - Super save (novo)
O comando limpa o desenho (PURGE ALL) removendo da memória qualquer elemento não usado (layers, blocks, estilos de dimensões etc), dá zoom extents, coloca o layer 0 como corrente, e salva.

### TT - Transferir textos
Na verdade ele copia o texto de um lugar e transfere para outro sem apagar o original.
### UNT - Unir textos
Une dois ou mais textos em um.
Não apaga os textos originais.