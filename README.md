# qgiswebmap
Plugin PyQGIS para exportar mapas web HTML/Leaflet interativos preservando a simbologia nativa do QGIS (simples, categorizada, graduada e regras), ícones geométricos e de ponto (imagem/URL), áreas preenchidas ou só contorno, tabelas de popup/hover e estilo por camada, prévia e posição livre de camadas e legenda.


qgiswebmap

Complemento para QGIS 3.x (PyQGIS) que exporta camadas vetoriais de um projeto diretamente para um mapa web interativo em HTML autossuficiente (Leaflet.js), preservando a simbologia nativa do QGIS e oferecendo tabelas configuráveis para atributos, popups/hover, estilos por camada e posicionamento de controles.

Principais recursos

Simbologia nativa do QGIS: extração de QgsSingleSymbolRenderer, QgsCategorizedSymbolRenderer, QgsGraduatedSymbolRenderer e QgsRuleBasedRenderer com avaliação por feição (QgsExpressionContext + QgsRenderContext).

Configuração por tabela:

Popup/Hover: ativação, modo (Campos marcados, Template personalizado, Apenas texto extra, Oculto), exibição (Popup + Hover, Apenas Hover, Apenas Popup) e texto/HTML extra por camada.

Simbologia: visibilidade inicial, geometria (Ponto, Linha, Área), modo de área (Preenchido ou Só contorno), cores de preenchimento e borda, espessura, opacidade e ícones personalizados para pontos (com conversão de arquivos locais para Base64).

Legenda e controles sincronizados: posições independentes (topright, topleft, bottomright, bottomleft) para o seletor de camadas e para a legenda recolhível, atualizada nos eventos overlayadd e overlayremove.

Reprojeção e saída standalone: conversão automática para EPSG:4326 (QgsGeometry + asJson()), serialização segura de atributos e aba de Prévia antes da geração do HTML.


Instalação no QGIS

Copie a pasta qgiswebmap para o diretório de complementos do seu perfil:

C:\Users\<SEU_USUARIO>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\qgiswebmap\


Ative o complemento em Complementos → Gerenciar e Instalar Complementos → Instalados.

Após atualizar dialog.py durante o desenvolvimento, remova __pycache__ e rode no Console Python do QGIS:

reloadPlugin("qgiswebmap")


Documentação e uso

Documentação completa: docs/documentacao_qgiswebmap.md

Tutorial prático: docs/tutorial_qgiswebmap.md

Requisitos e licença

QGIS: 3.x (PyQGIS / Qt).

Navegador: acesso à internet para carregar tiles de mapa base e scripts do Leaflet via CDN ao abrir o .html gerado.

Licença: verifique o arquivo LICENSE do repositório (ex.: GPL-2.0+ ou MIT).
