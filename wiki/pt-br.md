[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · **Português (Brasil)** · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: ajuda e solução de problemas

**[Relatar um problema](https://github.com/fibo3090-code/uni-tf3/issues/new?template=pt-br.yml)**

O Uni ainda não foi lançado: este guia descreve a primeira versão. Os nomes em *itálico* são os do jogo em inglês.

## O jogo trava ou congela

1. Abra o jogo de novo e carregue um jogo salvo **antes** do problema. Para os salvamentos automáticos: *Load Game* e depois o ícone de configurações no cartão do seu jogo.
2. Se acontecer de novo no mesmo momento, [procure o mod culpado](#fault).
3. Nos dois casos, [envie um relatório](#report) com os [arquivos do travamento](#files). Depois de um travamento, o Uni mostra um ponto no botão dele e oferece ajuda.

## O jogo não abre

1. **Verifique os arquivos do jogo.** Steam: clique com o botão direito no jogo, *Properties*, depois a opção que verifica os arquivos. Epic: os três pontos ao lado do jogo, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Atualize o driver** da placa de vídeo.
3. **Com o jogo fechado, apague a pasta `shader_cache`.** Ela fica ao lado de [`crash_dump`](#files), e o jogo a cria de novo. Não apague mais nada ali: seus jogos salvos estão no mesmo lugar.

## Um jogo salvo não carrega

- **O botão *Load Game* está cinza:** provavelmente falta um mod. Clique no ícone de configurações do cartão do jogo, veja a lista de mods e inscreva-se de novo no que falta.
- **O jogo trava ao carregar:** desative todos os mods para este carregamento, saia da conta no *Mod Hub* e abra o jogo de novo. É só um teste: **não salve por cima do seu jogo**, sem os mods ele pode ser danificado.

## O Uni não aparece

- **Inscrever-se não basta:** um mod é ativado em cada jogo. Jogo novo: a aba *Add Mods* e depois *Activate*. Jogo existente: o ícone de configurações do cartão e depois a lista de mods.
- **Ative também o Uni: Core.** Todos os outros mods do Uni precisam dele.
- **O download falha (erro 20997):** no *Mod Hub*, clique no seu nome, saia da conta e entre de novo.

<a name="fault"></a>

## Encontrar o mod culpado

1. Comece um **jogo novo** só com os mods do Uni. Se o problema aparecer, ele vem do Uni: envie um relatório.
2. Se não aparecer, reative os outros mods metade por vez, até ele voltar. O culpado está na última metade: divida-a de novo.
3. Diga o nome desse mod no relatório, mesmo que não seja o Uni: dois mods podem se atrapalhar. Isso também serve quando o jogo está lento.

<a name="files"></a>

## Encontrar os arquivos do travamento

Na janela de relatório do Uni, **Abrir a pasta de travamentos**. Sem o Uni: *Settings* do jogo, *Advanced*, *Open User Data Folder*, depois a pasta `crash_dump`. Se o jogo não abrir, procure aqui:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Pegue o arquivo `.json` mais recente e o `.txt` do mesmo horário. Faça isso antes de abrir o jogo de novo se quiser o `stdout.txt`: ele é reescrito a cada início.

**Esses arquivos podem conter o nome da sua conta do Windows.** Procure e apague antes de enviar, pois os relatórios são públicos.

## Remover o Uni de um jogo

1. Abra **Configurações do Uni**, a aba **Remover o Uni**, depois **Preparar a remoção**. Deixe o jogo rodar até o Uni dizer que está tudo pronto.
2. Salve, saia e desative os mods do Uni para este jogo. O jogo dirá que faltam mods: é normal.

<a name="report"></a>

## Relatar um problema

1. No jogo, abra **Configurações do Uni** e depois **Relatar um problema**, embaixo. Esse botão chega com a primeira versão.
2. Diga o que deu errado. O jogo então dá um único endereço: copie-o.
3. Abra-o no navegador. O formulário aparece em português, já preenchido: clique em **Create**.

**O formulário está vazio?** No jogo, clique em **Salvar o relatório completo**, abra `uni_report.lua` com o Bloco de Notas e cole o texto no primeiro campo.

**No console, ou se o jogo não abrir:** [abra o formulário](https://github.com/fibo3090-code/uni-tf3/issues/new?template=pt-br.yml) diretamente. Adicione uma foto do cartão do relatório ou escreva "nenhum" no primeiro campo.

**Esta página é pública.** Todos podem ler o que você envia.

### O que o relatório contém

A versão do jogo, o idioma, os mods do Uni e suas versões, outros mods encontrados, o número de linhas e veículos, o tempo jogado, as configurações que você mudou e os erros que o Uni detectou. O jogo mostra tudo antes de você copiar. Ele não contém nome, empresa nem jogo salvo.

---

O problema também acontece sem nenhum mod? Então ele vem do jogo: [suporte da Urban Games](https://www.transportfever3.com/support/).
