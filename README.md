<img width="1280" height="480" alt="banner" src="https://github.com/user-attachments/assets/546509c4-76c6-4ca5-8129-1842f415a30d" />

Aplicativo para Linux, em GTK4 e libadwaita, que formata pendrives, cartões SD e discos USB.

> **Atenção:** formatar apaga **todos os dados** do disco escolhido. Faça uma cópia antes.
> O projeto ainda não foi testado em discos reais, apenas com discos simulados.

## Sumário

- [Recursos](#recursos)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atualização e remoção](#atualização-e-remoção)
- [Solução de problemas](#solução-de-problemas)
- [Desenvolvimento](#desenvolvimento)
- [Créditos e licença](#créditos-e-licença)

## Recursos

- Formatação **rápida**, **completa** (zeros e depois formatação) e **low level** (somente zeros, sem partições).
- Sistemas de arquivos exFAT, FAT32, NTFS, ext4 e Btrfs, conforme as ferramentas instaladas.
- Barra de progresso e aviso de conclusão.
- Tema claro, escuro ou do sistema, e opção de cantos arredondados.
- Proteções: lista apenas discos USB e SD, esconde discos com partes do sistema em uso, pede confirmação e não força a desmontagem.

![Interface](docs/interface.png)

## Requisitos

- Linux com UDisks2 e um agente de autenticação (o GNOME já inclui)
- Python 3 e PyGObject
- GTK 4 e libadwaita 1.5 ou superior
- Para cada sistema de arquivos: `exfatprogs`, `dosfstools`, `ntfs-3g` ou `ntfsprogs`, `e2fsprogs`, `btrfs-progs`

## Instalação

Baixe o pacote na página **Releases** deste repositório, abra o terminal na pasta do download e siga a seção da sua distribuição.

### Fedora

```bash
sudo dnf install ./disk-formatter-1.1-2.noarch.rpm
```

### Bazzite, Silverblue e outros sistemas atômicos

```bash
rpm-ostree install ./disk-formatter-1.1-2.noarch.rpm
systemctl reboot
```

### Debian e Ubuntu

```bash
sudo apt update
sudo apt install ./disk-formatter_1.1-2_all.deb
```

### Arch Linux e derivados

```bash
sudo pacman -U disk-formatter-1.1-2-any.pkg.tar.zst
```

As ferramentas de sistema de arquivos são opcionais no Arch:

```bash
sudo pacman -S --needed exfatprogs dosfstools ntfs-3g e2fsprogs btrfs-progs
```

### Flatpak (compilação local)

Na pasta do código-fonte, com o Flatpak instalado:

```bash
./flatpak.sh
```

### Pelo código-fonte, só para o seu usuário

Baixe o código (botão **Code → Download ZIP**), extraia e, dentro da pasta:

```bash
./install.sh
```

Esse modo não instala dependências. Use apenas um método de instalação por vez.

## Como usar

1. Conecte o pendrive ou disco USB e abra o **Disk Formatter**.
2. Selecione o disco na lista à esquerda. Confira o nome, o tamanho e o caminho (ex.: `/dev/sdb`).
3. Escolha o tipo de formatação, o sistema de arquivos e o nome do volume.
4. Clique em **Formatar…**, leia o aviso e confirme.
5. Aguarde a mensagem de conclusão antes de remover o disco.

| Tipo | Quando usar | Observação |
|---|---|---|
| Rápida | Uso normal | Os dados antigos podem ser recuperados |
| Completa | Antes de repassar o disco | Pode levar horas |
| Low level | Zerar o disco por inteiro | Deixa o disco sem partições |

Em SSDs e pendrives, gravar zeros não garante o apagamento total. As opções demoradas não podem ser canceladas pelo app.

Para conhecer a interface sem tocar em nenhum disco, rode na pasta do código:

```bash
python3 disk_formatter.py --demo
```

## Atualização e remoção

Para atualizar, instale o pacote da nova versão pelo mesmo método.

| Instalação | Comando para remover |
|---|---|
| Fedora | `sudo dnf remove disk-formatter` |
| Atômicos | `rpm-ostree uninstall disk-formatter` |
| Debian/Ubuntu | `sudo apt remove disk-formatter` |
| Arch | `sudo pacman -R disk-formatter` |
| Flatpak | `flatpak uninstall --user io.github.victormrbandeira.DiskFormatter` |

Para a instalação pelo código-fonte:

```bash
rm -rf ~/.local/share/disk-formatter
rm -f ~/.local/share/applications/io.github.victormrbandeira.DiskFormatter.desktop
rm -f ~/.local/share/icons/hicolor/scalable/apps/io.github.victormrbandeira.DiskFormatter.svg
```

## Solução de problemas

- **O disco não aparece:** somente discos USB e SD graváveis são listados. Discos internos, protegidos contra gravação ou usados pelo sistema ficam ocultos. Discos com LVM, RAID ou ZFS também.
- **Falta um sistema de arquivos na lista:** instale a ferramenta correspondente e reabra o app.
- **Erro de desmontagem:** feche arquivos, terminais e programas que estejam usando o disco.
- **O ícone antigo continua aparecendo:** encerre a sessão e entre novamente.

## Desenvolvimento

```bash
python3 tests/test_core.py   # testes com discos simulados
./build-packages.sh          # gera .deb, .rpm e Arch em dist/
```

O script de pacotes precisa de `dpkg-deb`, `rpmbuild`, `bsdtar` e `zstd`.

## Créditos e licença

Idealizado e programado por **Victor Moraes R. Bandeira**, com a ajuda do Claude Code AI.
O código, o ícone e este texto foram gerados com auxílio de IA.

Copyright (C) 2026 Victor Moraes R. Bandeira.

Software livre sob a **GNU GPL, versão 3.0 ou posterior**, distribuído sem qualquer garantia. Veja o arquivo [LICENSE](LICENSE).
