# Métodos de implantação e OverlayFS

[English](Deployment-Methods) · [Deutsch](Deployment-Methods-‐-deutsch) · [Français](Deployment-Methods-‐-français) · [Español](Deployment-Methods-‐-español) · [Italiano](Deployment-Methods-‐-italiano) · **Português** · [Русский](Deployment-Methods-‐-русский)

O Anvil pode implantar mods de duas formas. A seleção é guardada separadamente para cada instância de jogo em **Definições → Especialista → Implantação de mods**.

## Comparação

| | Links simbólicos (predefinição) | OverlayFS |
|---|---|---|
| Pasta do jogo | O Anvil cria links para os ficheiros dos mods | A pasta do jogo inalterada é coberta por uma camada de mods |
| Privilégios do sistema | Não são necessários | São necessários para montar e desmontar a camada |
| Formas de iniciar | Pelo Anvil; diretamente pelo Steam com implantação permanente | Qualquer forma enquanto a camada estiver montada |
| Escritas do jogo | Vão para a pasta normal do jogo | Vão para a pasta overwrite configurada |
| Limpeza | Os links são removidos depois de o jogo terminar | A montagem do kernel e a camada temporária são removidas depois de o jogo terminar |
| «Manter os mods na pasta do jogo» | Disponível | Oculto e sempre desativado |

## Links simbólicos

Os links simbólicos são o método predefinido. O Anvil cria links na pasta do jogo para os ficheiros dos mods ativos. Os conflitos seguem a ordem da lista de mods: um mod mais acima tem prioridade superior.

Depois de uma sessão de jogo monitorizada normalmente, o Anvil remove os links. O armazenamento original dos mods não é alterado.

### Manter os mods na pasta do jogo

Esta opção só está disponível com links simbólicos. Quando está ativa, os links permanecem depois de fechar o jogo e o Anvil. Assim, o jogo pode ser iniciado com mods diretamente pelo Steam ou por outro iniciador.

Informações importantes:

- A opção aplica-se apenas à instância de jogo atual.
- O Anvil desativa-a ao mudar para outra instância.
- Uma atualização do jogo ou a verificação dos ficheiros pode substituir ou remover os links. Depois disso, é necessário implantar novamente pelo Anvil.
- Não mova nem elimine a pasta de dados do Anvil enquanto os links estiverem implantados.
- Desative a opção antes de iniciar o jogo sem mods.

## OverlayFS

OverlayFS é uma funcionalidade do kernel Linux. O Anvil monta uma vista combinada diretamente sobre a pasta de jogo configurada:

```text
pasta do jogo visível
├─ camada de mods do perfil ativo
├─ pasta original do jogo
└─ escritas durante a execução → pasta overwrite
```

Os ficheiros originais do jogo não são substituídos. Enquanto a montagem está ativa, o Steam, o Proton e o jogo veem a vista combinada. Por isso, qualquer forma de iniciar funciona, incluindo o início direto pelo Steam.

### Processo

1. O Anvil lê o perfil, a ordem dos mods e as regras de implantação específicas do jogo.
2. Cria uma nova camada temporária a partir dos mods ativos.
3. Monta a camada sobre a pasta do jogo antes de o iniciar.
4. As escritas do jogo vão para a pasta overwrite configurada.
5. Só depois de o processo real do jogo terminar é que o Anvil desmonta o OverlayFS e remove a camada temporária.

A opção **«Manter os mods na pasta do jogo»** fica oculta com OverlayFS e é guardada como `false`. Uma montagem global do kernel não deve permanecer ativa sem o conhecimento do utilizador como um estado permanente antigo.

## Porque é necessária uma palavra-passe?

Montar e desmontar um sistema de ficheiros do kernel exige privilégios do sistema no Linux. O pedido da palavra-passe pertence ao `pkexec`/polkit, não ao Anvil. O Anvil nunca guarda a palavra-passe.

Sem configuração adicional, o sistema pede autorização durante a implantação. **«Configurar montagem sem palavra-passe…»** instala uma única vez:

- o auxiliar pertencente a root `/usr/local/libexec/anvil-overlay-mount`;
- uma regra polkit para o utilizador Linux atual.

Depois disso, apenas esse auxiliar fixo pode ser executado sem outro pedido de palavra-passe. O Anvil não autoriza deliberadamente qualquer script que possa ser alterado pelo utilizador.

## Requisitos

OverlayFS só está disponível quando as verificações são aprovadas:

- O kernel em execução suporta OverlayFS ou fornece um módulo overlay carregável.
- `pkexec`/polkit está instalado.
- O `python3` está instalado (o assistente de montagem precisa dele).
- Linux 5.11 ou mais recente.
- Os caminhos do jogo e da instância estão acessíveis.
- A pasta overwrite encontra-se num sistema de ficheiros Linux suportado, como ext4, btrfs ou xfs.

Se faltar algum requisito, o Anvil mantém a seleção guardada, mas desativa OverlayFS no diálogo e apresenta o motivo. Os links simbólicos continuam a ser o método seguro predefinido.

O OverlayFS também funciona quando o Anvil é executado como Flatpak: a montagem e a configuração do polkit são executadas no anfitrião através do `flatpak-spawn`, incluindo a regra sem palavra-passe depois de configurada.

## Segurança e resolução de problemas

- Execute atualizações do jogo e a verificação de ficheiros do Steam apenas quando OverlayFS estiver desmontado.
- Nunca altere manualmente a camada temporária, a pasta de trabalho ou a pasta overwrite enquanto a montagem estiver ativa.
- Se o jogo não tiver terminado corretamente, verifique primeiro se ainda existe um processo do jogo ou do iniciador em execução.
- Se a montagem continuar a pedir a palavra-passe depois da configuração, esta vem normalmente de uma versão anterior do Anvil: **Definições → Especialista → «Configurar de novo a montagem sem palavra-passe …»**.
- Se o pedido de palavra-passe for cancelado ao montar, o jogo não arranca: não deve correr sem os mods montados.
- Se depois de uma falha ficar uma camada montada, o Anvil remove-a no próximo arranque. Se a desmontagem falhar depois do jogo, o Anvil mostra uma mensagem.
- O script auxiliar só trabalha com pastas que te pertencem e nunca com pastas do sistema. **«Remover a configuração sem palavra-passe»** retira a permissão.
- Nomes de jogos com dois pontos ou vírgula (p. ex. «The Witcher 3: Wild Hunt») funcionam.
- Se o Anvil indicar um sistema de ficheiros não suportado, mova a pasta overwrite para ext4, btrfs ou xfs.
- Em caso de problemas, volte aos links simbólicos. O Anvil desmonta qualquer OverlayFS existente antes de mudar de método.

OverlayFS é deliberadamente opcional. As instâncias existentes permanecem configuradas com links simbólicos até o utilizador selecionar explicitamente OverlayFS.
