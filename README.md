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

## Aplicativo para Android (em teste)

Mede construções existentes: a câmera marca o contorno dos ambientes, você digita as medidas da trena e a planta vai para o Revit pelo Importar planta. Requer Android 8 ou mais novo e um celular compatível com ARCore.

**[Baixar o aplicativo Khoros Tools](https://github.com/Elnata001/khoros-tools/releases/tag/app-v0.6.1)**

## Ferramentas

Algumas ferramentas têm um vídeo curto, sem som, que toca sozinho aqui mesmo; ele pode levar alguns segundos para carregar. Clique no vídeo para abri-lo separado. Os vídeos são recriações ilustrativas da interface do Revit, com resultados calculados pelo plugin. No vídeo com arquivos da prefeitura, o site, o município e o terreno são fictícios.

### Projeto
| Ferramenta | O que faz |
|---|---|
| Índices urbanísticos | Calcula a taxa de ocupação, o coeficiente de aproveitamento e a taxa de permeabilidade, compara com os limites informados e cria a tabela para a folha.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/indices-urbanisticos.webp"><img src="videos/leves/indices-urbanisticos.webp" width="480" alt="Assistir ao vídeo: Índices urbanísticos"></a><br>Vídeo (74 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/indices-urbanisticos.mp4">baixar em alta definição</a> (MP4, 22 MB) |
| Importar planta | Lê uma planta em DXF ou DWG, ou medida com o [aplicativo Khoros Tools](#aplicativo-para-android-em-teste), e recria paredes, portas, janelas, vãos, ambientes e móveis em formas simples. Nas plantas do aplicativo, também alinha as paredes e unifica a espessura. |
| Gerenciador de Níveis | Cria, renomeia, muda a elevação e exclui níveis numa tabela, e cria as plantas deles. |
| Selecionar nível | Seleciona todos os elementos com base nos níveis escolhidos. |
| Clonar nível | Copia os elementos de um nível para outros, na mesma altura relativa. |

### Modificar
| Ferramenta | O que faz |
|---|---|
| Unir na vista | Une os elementos que se tocam na vista ou no projeto inteiro. |
| Unir laje, parede ou forro | Une ao elemento escolhido tudo o que encosta nele. |
| Desfazer união | Desfaz as uniões de um elemento ou da vista inteira. |

### Arquitetura
| Ferramenta | O que faz |
|---|---|
| Chanfro | Chanfra ou arredonda arestas de paredes, pisos, pilares, vigas e outros elementos, com prévia 3D.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/chanfro.webp"><img src="videos/leves/chanfro.webp" width="480" alt="Assistir ao vídeo: Chanfro"></a><br>Vídeo (76 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/chanfro.mp4">baixar em alta definição</a> (MP4, 12 MB) |
| Nervura | Transforma um piso em laje nervurada. Também faz forros e ripados de madeira.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/nervura.webp"><img src="videos/leves/nervura.webp" width="480" alt="Assistir ao vídeo: Nervura"></a><br>Vídeo (56 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/nervura.mp4">baixar em alta definição</a> (MP4, 21 MB) |
| Cobogó | Preenche uma parede-cortina com cobogós e tijolos de vidro num padrão desenhado por você.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/cobogo.webp"><img src="videos/leves/cobogo.webp" width="480" alt="Assistir ao vídeo: Cobogó"></a><br>Vídeo (35 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/cobogo.mp4">baixar em alta definição</a> (MP4, 27 MB) |
| Revestir | Cria revestimentos em 3D nas paredes: clapboard, ripado, tijolo aparente, placas e pedra.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/revestir.webp"><img src="videos/leves/revestir.webp" width="480" alt="Assistir ao vídeo: Revestir"></a><br>Vídeo (43 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/revestir.mp4">baixar em alta definição</a> (MP4, 19 MB) |

### Madeiramento
| Ferramenta | O que faz |
|---|---|
| Treliças | Gera as tesouras a partir do telhado modelado, plano ou curvo. |
| Terças, Caibros e Ripas | Distribuem as peças pelas águas do telhado, com as camadas encaixadas.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/madeiramento-revit.webp"><img src="videos/leves/madeiramento-revit.webp" width="480" alt="Assistir ao vídeo: Madeiramento"></a><br>Das treliças às ripas (38 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/madeiramento-revit.mp4">baixar em alta definição</a> (MP4, 23 MB) |
| Refazer madeiramento | Gera a estrutura de novo depois que o telhado muda. |

### Urbanismo
| Ferramenta | O que faz |
|---|---|
| Carregar topografia | Traz de um mapa o relevo, as ruas, os rios e as construções em 3D, e alinha a frente do lote ao projeto. Também usa arquivos da prefeitura em Shapefile, KML, GeoJSON ou DXF: as curvas de nível viram o terreno, e a faixa não edificável vira uma linha no projeto.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/carregar-topografia.webp"><img src="videos/leves/carregar-topografia.webp" width="480" alt="Assistir ao vídeo: Carregar topografia"></a><br>Com o mapa (39 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia.mp4">baixar em alta definição</a> (MP4, 27 MB)<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/carregar-topografia-prefeitura.webp"><img src="videos/leves/carregar-topografia-prefeitura.webp" width="480" alt="Assistir ao vídeo: Carregar topografia com arquivos da prefeitura"></a><br>Com arquivos da prefeitura (1 min 17 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/carregar-topografia-prefeitura.mp4">baixar em alta definição</a> (MP4, 27 MB) |
| Suavizar terreno | Suaviza as curvas de nível e as arestas do sólido topográfico. |
| Rede elétrica | Cria os postes ao longo das ruas, no espaçamento das concessionárias ou no que você definir, longe de garagens, esquinas e árvores. A fiação não é desenhada, mas o Plantar conta com ela. |
| Planificar vias | Projeta as rampas das ruas e molda o terreno, com pista, guia e calçada. Com os arquivos da prefeitura, usa a largura oficial de cada rua e ajusta a pista ao espaço entre os lotes.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/planificar-vias.webp"><img src="videos/leves/planificar-vias.webp" width="480" alt="Assistir ao vídeo: Planificar vias e Rebaixar"></a><br>Com o Rebaixar (57 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/planificar-vias.mp4">baixar em alta definição</a> (MP4, 19 MB) |
| Lotear | Divide a gleba em quadras e lotes a partir das ruas, confere as medidas da lei, propõe ruas novas e monta o quadro de áreas. |
| Piso tátil | Cria a sinalização tátil nas calçadas, com base na NBR 16537.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/piso-tatil.webp"><img src="videos/leves/piso-tatil.webp" width="480" alt="Assistir ao vídeo: Piso tátil"></a><br>Vídeo (40 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/piso-tatil.mp4">baixar em alta definição</a> (MP4, 14 MB) |
| Rebaixar | Faz a rampa de travessia, com base na NBR 9050, e o rebaixo para garagem. Aparece no vídeo do Planificar vias. |
| Norte | Cria um símbolo apontado para o norte verdadeiro ou gira o símbolo selecionado. |

### Paisagismo
| Ferramenta | O que faz |
|---|---|
| Plantar | Planta árvores nativas ao longo de calçadas e linhas ou espalhadas numa área, confere a distância até rede elétrica, postes, esquinas, garagens e travessias, e monta o quadro de mudas por espécie.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/plantar.webp"><img src="videos/leves/plantar.webp" width="480" alt="Assistir ao vídeo: Plantar"></a><br>Vídeo (59 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/plantar.mp4">baixar em alta definição</a> (MP4, 28 MB) |
| Canteiro | Transforma um canteiro modelado com paredes em família e o repete ao longo de uma linha, nas árvores, numa área ou nas calçadas. Cada cópia encaixa no terreno do lugar dela, e a tabela soma parede, área de plantio e substrato.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/canteiro.webp"><img src="videos/leves/canteiro.webp" width="480" alt="Assistir ao vídeo: Canteiro"></a><br>Vídeo (67 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/canteiro.mp4">baixar em alta definição</a> (MP4, 23 MB) |

### Famílias
| Ferramenta | O que faz |
|---|---|
| Criar família | Cria famílias paramétricas a partir de receitas, com uma biblioteca de exemplos em miniaturas. As portas saem com a representação correta em planta, as de correr abrem no 3D e o vão pode ter outros formatos, como arco. As receitas novas podem ser escritas com o Claude, a partir de uma descrição ou de uma imagem.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/criar-familia.webp"><img src="videos/leves/criar-familia.webp" width="480" alt="Assistir ao vídeo: criar família"></a><br>Vídeo (62 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/criar-familia.mp4">baixar em alta definição</a> (MP4, 17 MB) |
| Montar família | Transforma elementos do projeto em uma família, com portas e gavetas que abrem. Também permite editar a família e desmontá-la de volta nos elementos originais.<br><br><a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/leves/montar-familia.webp"><img src="videos/leves/montar-familia.webp" width="480" alt="Assistir ao vídeo: Montar família"></a><br>Vídeo (49 s) · <a href="https://github.com/Elnata001/khoros-tools/raw/main/videos/montar-familia.mp4">baixar em alta definição</a> (MP4, 21 MB) |

### KHOROS
| Ferramenta | O que faz |
|---|---|
| Menu | Monta a barra do seu jeito: quais ferramentas aparecem, em que ordem e em que tamanho. |

## Antes de usar em projeto

- O plugin está em fase de testes. Salve uma cópia do projeto antes de usar uma ferramenta pela primeira vez.
- O relevo do Carregar topografia vem de satélite, com um ponto a cada 30 m e erro de alguns metros, ou das curvas de nível da prefeitura, bem mais precisas. Serve para estudo e implantação preliminar e não substitui o levantamento topográfico.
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
