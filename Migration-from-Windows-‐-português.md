# Migração do Windows para Linux

Quer mover seus mods do Windows (MO2) para Linux (Anvil Organizer)? Este guia cobre todos os métodos disponíveis.

## Pré-requisitos

- Anvil Organizer instalado no Linux
- Acesso aos seus dados do MO2 (através de um dos métodos abaixo)

## Método 1: GoodbyeWindows Toolkit (Recomendado)

[GoodbyeWindows](https://github.com/Marc1326/GoodbyeWindows) é uma ferramenta gratuita que automatiza o processo de migração.

### Fluxo de trabalho

1. **Windows:** Executar GoodbyeWindows Exporter
2. **Windows:** Selecionar instância MO2 → exportar
3. **Transferir:** Mover arquivo .gbw por USB, nuvem ou rede
4. **Linux:** Executar GoodbyeWindows Importer → importar no Anvil

### Modos de exportação

| Modo | Tamanho | O que é transferido? |
|------|---------|---------------------|
| Apenas metadados (.gbw) | ~KB | Ordem de carregamento, IDs Nexus, categorias — mods precisam ser baixados novamente no Linux |
| Exportação completa | Vários GB | Todos os arquivos de mods + metadados para USB/disco externo |
| Rede | Vários GB | Transferência direta por LAN (sem USB necessário) |

## Método 2: Ler partição NTFS diretamente (Dual-Boot)

Se você tem Windows e Linux na mesma máquina, pode ler os dados do MO2 diretamente da partição Windows.

### Montar uma partição NTFS

**1. Encontrar sua partição:**

```bash
lsblk -f
```

Procure partições com `ntfs` ou `ntfs3` como sistema de arquivos. Tipicamente: `/dev/sda1`, `/dev/nvme0n1p3`, etc.

**2. Criar ponto de montagem:**

```bash
sudo mkdir -p /mnt/windows
```

**3. Montar a partição:**

```bash
sudo mount -t ntfs3 /dev/sda2 /mnt/windows
```

Substitua `/dev/sda2` pela sua partição real.

**4. Definir permissões (se o acesso for negado):**

```bash
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g),fmask=0022,dmask=0022 /dev/sda2 /mnt/windows
```

**5. Montagem automática na inicialização (opcional):**

Adicione esta linha em `/etc/fstab`:

```
/dev/sda2  /mnt/windows  ntfs3  defaults,uid=1000,gid=1000,fmask=0022,dmask=0022  0  0
```

> **Dica:** Use o UUID em vez de `/dev/sdX` para montagem mais confiável:
> ```bash
> blkid /dev/sda2
> ```
> No fstab: `UUID=XXXX-XXXX /mnt/windows ntfs3 defaults,uid=1000,gid=1000 0 0`

### Encontrar dados do MO2

Após a montagem, o MO2 normalmente está em:

```
/mnt/windows/Users/<Nome>/AppData/Local/ModOrganizer/
/mnt/windows/Modding/MO2/
/mnt/windows/Program Files/Mod Organizer 2/
```

## Método 3: Pen drive / Disco externo

1. **Windows:** Copiar pasta MO2 para o USB:
   - `mods/` — todas as pastas de mods
   - `profiles/` — ordem de carregamento e configurações
   - `ModOrganizer.ini` — configuração da instância
2. **Linux:** Conectar USB (geralmente monta automaticamente)
3. **Linux:** Copiar mods para instância Anvil ou usar GoodbyeWindows Importer

## Método 4: Transferência por rede (LAN)

Com o GoodbyeWindows Toolkit:

1. **Windows:** Iniciar Exporter → escolher "Transferência por rede"
2. **Windows:** Endereço IP e PIN são exibidos
3. **Linux:** Iniciar Importer → escolher "Rede" → inserir IP + PIN
4. Dados são transferidos diretamente pela rede local

> **Requisito:** Ambos os PCs devem estar na mesma rede.

## O que é transferido?

| Dados | Automático? | Notas |
|-------|-----------|-------|
| Ordem de carregamento (modlist.txt) | Sim | Convertido para formato Anvil v2 |
| Arquivos de mods | Depende do método | Exportação de metadados requer novo download |
| IDs Nexus | Sim | Permite download do Nexus Mods |
| Categorias | Sim | Mapeadas para categorias Anvil |
| Perfis | Sim | Todos os perfis são importados |
| Ordem de plugins | Sim | Para jogos com sistema de plugins (Skyrim, Fallout) |
| Ajustes INI | Não | Devem ser transferidos manualmente |
| Dados FNIS/Nemesis | Não | Devem ser regenerados no Linux |
| Saves | Não | Devem ser copiados manualmente |

## Lista de verificação para migração

- [ ] Todos os mods desejados anotados/exportados no Windows
- [ ] Chave API do Nexus Mod Manager pronta (para downloads)
- [ ] Distribuição Linux instalada com Anvil Organizer
- [ ] Jogo instalado no Linux (Steam/GOG com Proton)
- [ ] Espaço em disco suficiente para mods
- [ ] Para NTFS: Windows completamente desligado (sem Hibernação/Inicialização rápida!)

> **Importante:** Desative a Inicialização rápida do Windows, caso contrário a partição NTFS não pode ser montada com segurança! Configuração: Painel de Controle → Opções de Energia → Escolher a função dos botões de energia → Desativar inicialização rápida.

## Solução de problemas

### "Permissão negada" no NTFS

```bash
sudo ntfsfix /dev/sda2
sudo mount -t ntfs3 -o uid=$(id -u),gid=$(id -g) /dev/sda2 /mnt/windows
```

### Partição NTFS é somente leitura

A Inicialização rápida do Windows estava ativa. Solução:
1. Iniciar Windows → desativar Inicialização rápida → desligar
2. Ou: `sudo ntfsfix -d /dev/sda2`

### Arquivos de mods têm maiúsculas/minúsculas erradas

Linux diferencia maiúsculas de minúsculas, Windows não. Anvil Organizer lida com isso automaticamente durante o deployment.
