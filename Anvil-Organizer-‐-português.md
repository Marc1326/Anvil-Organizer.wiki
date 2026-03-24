# Anvil Organizer (Português)

Um gerenciador de mods nativo para Linux — a alternativa de código aberto ao Mod Organizer 2.

> ⚠️ **Desenvolvimento inicial** — Anvil Organizer está em desenvolvimento ativo. Espere bugs e mudanças.

## Jogos suportados

| Jogo | Motor | Estado |
|------|-------|--------|
| Cyberpunk 2077 | REDengine 4 | ✅ Suporte completo |
| Baldur's Gate 3 | Divinity Engine | ✅ Suporte completo |
| The Witcher 3 | REDengine 3 | ✅ Suporte completo |
| Red Dead Redemption 2 | RAGE | ✅ Suporte completo |
| Skyrim Special Edition | Creation Engine | 🔧 Em desenvolvimento (sistema de load-order pendente) |
| Fallout 4 | Creation Engine | ✅ Suporte completo (F4SE Proton Shim, empacotamento BA2) |
| Starfield | Creation Engine 2 | ✅ Suporte completo (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin pronto (não testado) |
| Fallout 3 | Gamebryo | ⚠️ Plugin pronto (não testado) |
| Morrowind | Gamebryo | ⚠️ Plugin pronto (não testado) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin pronto (não testado) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin pronto (não testado) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin pronto (não testado) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin pronto (não testado) |

## Funcionalidades

- Aplicação Linux nativa (Python + PySide6/Qt)
- Suporte multi-jogo via sistema de plugins
- Sistema de perfis com mods ativos por perfil (melhor que o MO2!)
- Implantação baseada em links simbólicos (sem sistema de arquivos virtual)
- Integração com a API do Nexus Mods (SSO-Login, chave API, downloads diretos, links nxm://)
- Aba de informações Nexus — obter detalhes do mod com um clique, visualizar no diálogo de detalhes
- Detecção de conflitos com indicadores visuais
- Categorias de mods com atribuição primária/secundária
- Detecção automática de frameworks e instalação direta (CET, RED4ext, F4SE, SFSE, etc.)
- Framework Reverse-Sync — detecta versões mais recentes de frameworks e as preserva
- Separadores dobráveis com cores personalizadas
- Arrastar com seleção múltipla: mover vários mods ao mesmo tempo
- Painel de filtros com chips de propriedades e categorias
- Backup e restauração (ZIP com preservação de meta.ini)
- Verificação automática de atualizações (GitHub Releases)
- Navegador de saves (visualização de saves, abrir no gerenciador de arquivos)
- Destaque de conflitos de mods (clique no mod → vencedores verde, perdedores vermelho)
- Diálogo de detalhes do mod com navegação próximo/anterior e aba de imagens
- Gerenciador de links NXM (downloads com um clique do Nexus Mods)
- Bloqueio de jogo ativo — a interface é bloqueada enquanto um jogo está em execução
- F4SE Proton Shim (habilita F4SE no Linux/Proton — estreia mundial!)
- SFSE Proton Shim (habilita SFSE no Linux/Proton)
- BG3 lista de mods unificada com auto-deploy para modsettings.lsx
- BG3 suporte a frameworks (NativeModLoader, BG3WASD)
- Multilíngue (7 idiomas: EN, DE, ES, FR, IT, PT, RU)
- Painel de logs para depuração

## Páginas

- [Instalação](Installation-‐-português)
