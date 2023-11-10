# Mapas configuracionais a partir dos dados do Open Street Map
Workflow e recomendações de ferramentas para preparar mapas viários a partir do OSM.

![Fluxograma dos passos e ferramentas sugeridos para a preparação de mapas configuracionais a partir do Open Street Map](https://github.com/citysciencegroup/configurational_maps_from_osm/blob/main/Proposta%20de%20fluxograma%20final.png)

## Passos preliminares
1. Instalar os modelos gráficos fornecidos neste repositório, conforme instruções disponíveis [[aqui|Como instalar modelos gráficos do QGIS]].
2. Instalar o plugin "PST" para o QGIS. AS instruções e o link para os arquivos do plugin podem ser encontrados [[aqui|Como instalar o plugin PST para o QGIS]].

## Passo 1: baixar vias do OSM
Aplicar o modelo gráfico do QGIS "**OSM_01_Baixa_vias_OSM.model3**". Editar a caixa que define a query de busca para adaptar ao local para o qual se pretende baixar as vias.

## Passo 2: selecionar as vias do OSM pertinentes
Aplicar o modelo gráfico do QGIS "**OSM_02_Seleciona_vias_de_interesse.model3**". Checar se os resultados estão satisfatórios ou se há tipos de vias faltando ou sobrando.

## Passo 3: complementar manualmente as vias
Se o resultado dos passos anteriores mostrar que há vias desconectadas que não deveriam estar assim, é necessário criar uma nova camada independente com as linhas que as reconectarão aos restante do sistema viário. O modelo gráfico 3 faz essa união das camadas.

Aplicar o modelo gráfico do QGIS "**OSM_03_Complementa_vias_manualmente.model3**" (se necessário).

## Passo 4: fazer a limpeza preliminar do mapa de vias (OSM + complementações manuais)
Aplicar o modelo gráfico do QGIS "**OSM_04_Limpeza_preliminar.model3**"

## Passo 5: preparação do mapa de segmentos
Aplicar a ferramenta Vector > PST > **Create Segment Map**.

## Passo 6: corrigir linhas e ilhas isoladas
* **Opção 1**: manualmente usando a ferramenta "**Verify layer**" do plugin Space Syntax Toolkit. Nesse caso, a exclusão das linhas deve ser feita manualmente colocando a camada no modo de edição, selecionando as linhas e apertando "Delete". É possível clicar em cada erro apresentado na lista de erros encontrados pela ferramenta para selecionar e visualizar a linha automaticamente.
* **Opção 2**: automaticamente usando a ferramenta "Prepare Network" do plugin sDNA com a opção "REPAIR" (em vez de "DETECT") ativada. Caso a opção seja por esse caminho, é importante verificar o resultado final para checar se a ferramenta não está excluindo linhas que não deveriam ser excluídas.

## Passo 7: Cálculo das medidas sintáticas
* Calcular Integração: Vector > PST > Angular Integration
* Calcular Escolha: Vector > PST > Angular Betweenness