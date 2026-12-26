# KHOROS Tools

Plugin para o Autodesk Revit que reúne, numa aba própria, ferramentas para várias etapas da modelagem de um projeto.

O KHOROS Tools surgiu da vontade de facilitar diversas etapas da modelagem de um projeto. Para isso, foram criadas ferramentas que faltavam no Revit ou que, de forma nativa, eram pouco intuitivas.

**[Baixar a versão mais recente](https://github.com/Elnata001/khoros-tools/releases/latest)**

## Como instalar

1. Feche o Revit.
2. Abra a [página da versão mais recente](https://github.com/Elnata001/khoros-tools/releases/latest) e baixe o arquivo que termina em `Instalador.exe`.
3. Execute o instalador. As versões do Revit encontradas no computador já vêm marcadas. Não é preciso ser administrador.
4. Abra o Revit. As ferramentas ficam na aba **KHOROS**. Se o Revit perguntar sobre o plugin, escolha **Sempre carregar**.

O instalador ainda não tem assinatura digital, então o Windows pode mostrar um aviso de aplicativo não reconhecido. Se você baixou o arquivo desta página, clique em **Mais informações** e depois em **Executar assim mesmo**.

**Requisitos:** Windows 10 ou 11 e Revit 2024, 2025, 2026 ou 2027. Os testes são feitos principalmente no Revit 2027.

**Atualizações:** ao abrir o Revit, o plugin avisa quando há versão nova. Se você aceitar, ela é instalada quando o Revit for fechado.

## Vídeos

Clique na imagem para ver a animação no navegador; ela pode levar alguns segundos para carregar. Para assistir com mais qualidade, baixe o MP4. Os vídeos não têm som.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia.gif"><img src="videos/capas/carregar-topografia.jpg" alt="Assistir ao vídeo: Carregar topografia"></a><br><b>Carregar topografia</b> (39 s)<br>Busca um endereço e traz o relevo, as ruas e as construções.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia.mp4">Baixar em alta definição</a> (MP4, 27 MB)</td>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia-prefeitura.gif"><img src="videos/capas/carregar-topografia-prefeitura.jpg" alt="Assistir ao vídeo: Carregar topografia com arquivos da prefeitura"></a><br><b>Carregar topografia com arquivos da prefeitura</b> (1 min 17 s)<br>Importa Shapefiles, encontra o lote pelo cadastro e alinha a frente ao projeto.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia-prefeitura.mp4">Baixar em alta definição</a> (MP4, 27 MB)</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/planificar-vias.gif"><img src="videos/capas/planificar-vias.jpg" alt="Assistir ao vídeo: Planificar vias e Rebaixar"></a><br><b>Planificar vias e Rebaixar</b> (57 s)<br>Molda as ruas no terreno e faz a rampa de travessia e a entrada de garagem.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/planificar-vias.mp4">Baixar em alta definição</a> (MP4, 19 MB)</td>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/madeiramento-revit.gif"><img src="videos/capas/madeiramento-revit.jpg" alt="Assistir ao vídeo: Madeiramento"></a><br><b>Madeiramento</b> (38 s)<br>Gera treliças, terças, caibros e ripas a partir do telhado.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/madeiramento-revit.mp4">Baixar em alta definição</a> (MP4, 23 MB)</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/montar-familia.gif"><img src="videos/capas/montar-familia.jpg" alt="Assistir ao vídeo: Montar família"></a><br><b>Montar família</b> (49 s)<br>Transforma um gabinete em família, com porta e gaveta que abrem.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/montar-familia.mp4">Baixar em alta definição</a> (MP4, 21 MB)</td>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/revestir.gif"><img src="videos/capas/revestir.jpg" alt="Assistir ao vídeo: Revestir"></a><br><b>Revestir</b> (43 s)<br>Aplica pedra, ripado e tijolo em 3D nas paredes.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/revestir.mp4">Baixar em alta definição</a> (MP4, 19 MB)</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/cobogo.gif"><img src="videos/capas/cobogo.jpg" alt="Assistir ao vídeo: Cobogó"></a><br><b>Cobogó</b> (35 s)<br>Desenha o padrão e preenche a parede-cortina.<br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/cobogo.mp4">Baixar em alta definição</a> (MP4, 27 MB)</td>
</tr>
</table>

Os vídeos são recriações ilustrativas da interface do Revit, com resultados calculados pelo plugin. No vídeo com arquivos da prefeitura, o site, o município e o terreno são fictícios.

## Ferramentas

### Projeto
| Ferramenta | O que faz |
|---|---|
| Gerenciador de Níveis | Cria, renomeia, muda a elevação e exclui níveis numa tabela, e cria as plantas deles. |
| Selecionar nível | Seleciona todos os elementos com base nos níveis escolhidos. |
| Clonar nível | Copia os elementos de um nível para outros, na mesma altura relativa. |
| Índices urbanísticos | Calcula a taxa de ocupação, o coeficiente de aproveitamento e a taxa de permeabilidade, compara com os limites informados e cria a tabela para a folha. |

### Arquitetura
| Ferramenta | O que faz |
|---|---|
| Chanfro | Chanfra ou arredonda arestas de paredes, pisos, pilares, vigas e outros elementos, com prévia 3D. |
| Nervura | Transforma um piso em laje nervurada. Também faz forros e ripados de madeira. |
| Cobogó | Preenche uma parede-cortina com cobogós e tijolos de vidro num padrão desenhado por você. |
| Revestir | Cria revestimentos em 3D nas paredes: clapboard, ripado, tijolo aparente, placas e pedra. |

### União
| Ferramenta | O que faz |
|---|---|
| Unir na vista | Une os elementos que se tocam na vista ou no projeto inteiro. |
| Unir laje, parede ou forro | Une ao elemento escolhido tudo o que encosta nele. |
| Desfazer união | Desfaz as uniões de um elemento ou da vista inteira. |

### Madeiramento
| Ferramenta | O que faz |
|---|---|
| Treliças | Gera as tesouras a partir do telhado modelado, plano ou curvo. |
| Terças, Caibros e Ripas | Distribuem as peças pelas águas do telhado, com as camadas encaixadas. |
| Refazer madeiramento | Gera a estrutura de novo depois que o telhado muda. |

### Topografia
| Ferramenta | O que faz |
|---|---|
| Carregar topografia | Traz de um mapa o relevo, as ruas, os rios e as construções em 3D, e alinha a frente do lote ao projeto. Também usa arquivos da prefeitura em Shapefile, KML, GeoJSON ou DXF. |
| Suavizar terreno | Suaviza as curvas de nível e as arestas do sólido topográfico. |
| Planificar vias | Projeta as rampas das ruas e molda o terreno, com pista, guia e calçada. |
| Piso tátil | Cria a sinalização tátil nas calçadas, com base na NBR 16537. |
| Rebaixar | Faz a rampa de travessia, com base na NBR 9050, e o rebaixo para garagem. |
| Norte | Cria um símbolo apontado para o norte verdadeiro ou gira o símbolo selecionado. |

### Famílias
| Ferramenta | O que faz |
|---|---|
| Criar família | Cria famílias paramétricas a partir de receitas, com uma biblioteca de exemplos. As receitas novas podem ser escritas com o Claude, a partir de uma descrição ou de uma imagem. |
| Montar família | Transforma elementos do projeto em uma família, com portas e gavetas que abrem. Também permite editar a família e desmontá-la de volta nos elementos originais. |

## Antes de usar em projeto

- O plugin está em fase de testes. Salve uma cópia do projeto antes de usar uma ferramenta pela primeira vez.
- O relevo do Carregar topografia vem de satélite, com um ponto a cada 30 m e erro de alguns metros. Serve para estudo e implantação preliminar e não substitui o levantamento topográfico.
- Os resultados ligados a normas e à legislação ajudam no projeto, mas a conferência continua sendo do responsável técnico.

## Encontrou um problema?

Abra uma [issue](https://github.com/Elnata001/khoros-tools/issues) contando o que você fez, o que esperava e o que aconteceu. Informe a versão do Revit e a do plugin, que aparece em **KHOROS > Sobre**.

Se possível, anexe o arquivo `log.txt`: a janela **Sobre** tem um link que abre a pasta dele. Esta página é pública e o registro pode conter nomes de arquivos e coordenadas do seu projeto, então confira o conteúdo antes de enviar.

## Dados e créditos

O Carregar topografia usa bases abertas:

- Ruas, rios, construções, mapa e busca: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL.
- Relevo na América do Sul: ANADEM (UFRGS / ANA), CC BY 4.0.
- Relevo nas demais regiões: Copernicus GLO-30, © DLR / Airbus / ESA.
- Construções complementares: Overture Maps Foundation, com Microsoft Building Footprints e Google Open Buildings, ODbL.
- Altura das construções: Google Open Buildings 2.5D Temporal, CC BY 4.0.

Texturas do terreno e das vias: [Poly Haven](https://polyhaven.com), CC0.

Autodesk e Revit são marcas da Autodesk, Inc. O KHOROS Tools é um projeto independente, sem vínculo com a Autodesk.
