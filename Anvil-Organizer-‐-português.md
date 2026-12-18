# Anvil Organizer (Português)

Um gerenciador de mods nativo para Linux — a alternativa de código aberto ao Mod Organizer 2.

> ✅ **Funcionalidades concluídas** — O conjunto geral de funcionalidades está completo. O desenvolvimento continua com correções de erros, plugins de jogos e aplicações auxiliares exigidas por jogos específicos.

## Jogos suportados (7 completos + 28 Beta)

### Suporte completo

| Jogo | Motor | Notas |
|------|-------|-------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, empacotamento BA2, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, empacotamento BA2, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 jogos — plugin pronto, comentários bem-vindos)

| Jogo | Motor |
|------|-------|
| Mount & Blade II: Bannerlord | TaleWorlds Engine |
| Blade & Sorcery | Unity |
| Control | Northlight Engine |
| Dark Souls: Remastered | FromSoftware Engine |
| Darkest Dungeon | Custom Engine |
| Divinity: Original Sin Enhanced Edition | Divinity Engine |
| Dragon Age 2 | Eclipse Engine |
| Dragon Age: Origins | Eclipse Engine |
| Dragon's Dogma: Dark Arisen | MT Framework |
| Elden Ring | FromSoftware Engine |
| Fallout 3 | Gamebryo |
| Final Fantasy VII Remake | Unreal Engine 4 |
| Hogwarts Legacy | Unreal Engine 5 |
| Kingdom Come: Deliverance | CryEngine |
| Monster Hunter: World | MT Framework |
| Morrowind | Gamebryo |
| NieR: Automata | Custom Engine |
| No Man's Sky | Custom Engine |
| Oblivion Remastered | Unreal Engine 5 |
| Sekiro: Shadows Die Twice | FromSoftware Engine |
| Stardew Valley | Custom (SMAPI) |
| Stellar Blade | Unreal Engine 4 |
| Subnautica | Unity |
| The Witcher | Aurora Engine |
| The Witcher 2 | REDengine |
| Valheim | Unity |
| Fallout: New Vegas | Gamebryo |
| Ghost Recon Breakpoint | AnvilNext / Forge |

## Funcionalidades

- Aplicação Linux nativa (Python + PySide6/Qt)
- Suporte multi-jogo via sistema de plugins
- Gerenciamento de armazenamento para componentes, instâncias de jogos e o diretório de dados completo do Anvil
- Sistema de plugins aberto — adicionar novos jogos pela interface (Arquivo → Criar plugin de jogo)
- Editor de plugins para modificar plugins de jogos existentes
- Definições de frameworks baseadas em JSON
- Sistema de perfis com mods ativos por perfil (melhor que o MO2!)
- Subseparadores: um nível dentro de um separador, como uma subpasta (clique direito → Todos os mods → Criar subseparador). Ficam recuados e podem ser recolhidos, arrastados (os seus mods vão junto), renomeados e coloridos. O que um separador controla (partilha a partir do Default, pasta de destino, perfil) continua a valer para todo o seu bloco. Não para Baldur's Gate 3
- Ativar os mods de um separador: clique direito no separador → «Ativar todos no separador» ou «Desativar todos no separador». Os mods dos seus subseparadores contam também. «Ativar todos» (perfil inteiro) pergunta antes.
- Primeira ligação de um perfil recém-criado ao Default: uma janela pergunta quais mods do Default o perfil recebe – copiar de outro perfil, começar vazio ou marcá-los um a um. Antes é feito um backup
- Implantação por links simbólicos como predefinição, com OverlayFS opcional
- Integração com a API do Nexus Mods (SSO-Login, chave API, downloads diretos, links nxm://)
- Aba de informações Nexus — obter detalhes do mod com um clique, visualizar no diálogo de detalhes
- Detecção de conflitos com indicadores visuais
- Categorias de mods com atribuição primária/secundária
- Detecção automática de frameworks e instalação direta (CET, RED4ext, F4SE, SFSE, SKSE64, etc.)
- Framework Reverse-Sync — detecta versões mais recentes de frameworks e as preserva
- Crash-Helper para Cyberpunk 2077 (☰ / Ferramentas → Crash-Helper): salva os logs depois de cada partida, mostra o suspeito com provas, sessões, saúde e requisitos, toca o sino a cada novo travamento e a “Bisseção” encontra um mod que não escreve nada no log; o alerta precoce mostra erros novos de um mod (“rachadura”) antes do travamento e sugere o que fazer (desativar o mod, ativar um requisito, página do Nexus); com o Advanced Crash Reporter, também confere se cada mod ativado chega ao jogo; a página “Ordem de carregamento” encontra mods que se atrapalham no jogo (um patch abaixo do original, dois corpos, um mod de pés a mais, variantes ativadas ao mesmo tempo …), explica por quê e corrige a ordem com um clique; em “Interferem” mostra mods que substituem o mesmo ponto do jogo ou que o Nexus marca como substituídos ou incompatíveis, com “Testar separadamente” (bisseção só com esses dois mods) e “É intencional”; vários mods para o mesmo tema (direção, lojas de ripperdocs, preços, trânsito) aparecem como dica; em vermelho aparecem também dois mods que precisam do mesmo espaço de cyberware (p. ex. Raven Gemini 3 e Edgerunner Expanded; um patch que libera o espaço é reconhecido); ao instalar e ao ativar um mod, o sino avisa quando ele atrapalha um ativo
- Patches do jogo no Cyberpunk 2077: uma vez por dia o Anvil pergunta ao Steam pela versão mais recente do jogo (pode ser desligado: Configurações → Lista de mods; o Steam só vê o endereço IP). Se o seu jogo for mais antigo, o Anvil pergunta antes de baixar uma atualização de mod ou framework que provavelmente já foi feita para o novo patch (“Baixar todas as atualizações” as deixa de fora no início), e antes de o Steam atualizar o jogo ao iniciar enquanto frameworks ainda não tiverem atualização. Mods que não funcionaram no último início (rejeitados pelo RED4ext ou com script que não compila) mostram uma ampulheta na coluna “Versão”; ela some assim que o mod volta a funcionar
- Verificação própria de atualizações de frameworks: uma vez por dia no Nexus, mostrada na secção de frameworks e, antes de atualizar, uma janela com a versão instalada e a nova, a versão do jogo e as alterações
- Separadores dobráveis com cores personalizadas
- Arrastar com seleção múltipla: mover vários mods ao mesmo tempo
- Painel de filtros com chips de propriedades e categorias
- Backup e restauração (um ZIP por instância: ordem de carregamento, mods ativos, lista de plugins, grupos e configurações de jogo de todos os perfis, frameworks ligados/desligados, categorias, propriedades, meta.ini e escolhas FOMOD — sem ficheiros de mods). O restauro sobrescreve no jogo os INI do perfil a que pertencem nesse momento (normalmente o ativo), exceto se o jogo estiver em execução, «INIs locais» estiver desligado ou a limpeza da pasta do jogo falhar
- Verificação de atualizações apenas em instalações a partir do código-fonte (git): Ajuda → Procurar atualizações. As versões Flatpak, AUR e AppImage não procuram atualizações sozinhas
- Navegador de saves (visualização de saves, abrir no gerenciador de arquivos)
- Destaque de conflitos de mods (clique no mod → vencedores verde, perdedores vermelho)
- Diálogo de detalhes do mod com navegação próximo/anterior e aba de imagens
- Gerenciador de links NXM (downloads com um clique do Nexus Mods)
- Bloqueio de jogo ativo — a interface é bloqueada enquanto um jogo está em execução
- SKSE64 Proton Shim (habilita SKSE64 no Linux/Proton para Skyrim SE)
- F4SE Proton Shim (habilita F4SE no Linux/Proton — estreia mundial!)
- SFSE Proton Shim (habilita SFSE no Linux/Proton)
- BG3 lista de mods unificada com auto-deploy para modsettings.lsx
- BG3 suporte a frameworks (NativeModLoader, BG3WASD)
- Implantação nativa de arquivos Forge do Ghost Recon Breakpoint com backup e restauração verificados
- Multilíngue (7 idiomas: EN, DE, ES, FR, IT, PT, RU)
- Painel de logs para depuração

## Páginas

- [Métodos de implantação e OverlayFS](Deployment-Methods-‐-português)
- [Instalação](Installation-‐-português)
