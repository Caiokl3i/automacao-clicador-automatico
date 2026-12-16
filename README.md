# Clicador Automático

![HTML](https://img.shields.io/badge/HTML%2FCSS%2FJS-arquivo%20%C3%BAnico-E34F26?logo=html5&logoColor=white)
![Windows](https://img.shields.io/badge/plataforma-Windows-0078D6?logo=windows&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

Automação de cliques para Windows num único arquivo HTML: captura pontos da tela, clica neles em
sequência e pode escrever textos que mudam a cada rodada.

![Clicador Automático](docs/imagens/clicador.png)

> **Sobre este repositório.** Projeto pessoal, publicado como demonstração e portfólio. Ele roda
> como artefato do Claude, que dá à página acesso à área de trabalho do Windows.

---

## Sumário
- [O que ele faz](#o-que-ele-faz)
- [Como usar](#como-usar)
- [Como funciona](#como-funciona)
- [Estrutura](#estrutura)
- [Desenvolvimento](#desenvolvimento)
- [Licença](#licença)

---

## O que ele faz

- **Captura pontos** da tela: com contagem de 3 s ou pelo atalho <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd>.
- **Clica em sequência** depois de uma espera inicial, com intervalo entre cliques e número de
  repetições (0 = sem fim).
- **Clicar e escrever**: num ponto, apaga caracteres e escreve um texto. Com um texto por linha, ele
  alterna a cada rodada (1, 2, 1, 2…).
- **Presets**: cada um com seus pontos, tempos e uma cor. Dá para criar, duplicar e excluir.
- **Parada de emergência**: segurar <kbd>Esc</kbd> ou <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd>
  para tudo, mesmo com a janela minimizada.
- Pode **minimizar a própria janela** ao iniciar, para não atrapalhar os cliques.

## Como usar

1. Abra o artefato **"Clicador Automático"** no app do Claude e conceda as permissões
   (`full-access` e `shortcuts`).
2. Crie um preset, capture os pontos e ajuste os tempos.
3. Clique em **Iniciar**. Para parar, segure <kbd>Esc</kbd>.

Os presets ficam salvos em `clicador-automatico.json`, na sua pasta de usuário.

## Como funciona

- A página declara as permissões no manifesto (`claude-artifacts-manifest`) e usa a API
  `claude.use("desktop")` do artefato.
- Os cliques, a captura da posição do mouse e a digitação são feitos por um processo do PowerShell
  (`System.Windows.Forms` e `UI Automation`), controlado pela página.
- Os atalhos globais são registrados com `desktop.globalShortcut`.

Abrindo o `index.html` direto no navegador, a página aparece, mas não clica: a API do desktop só
existe dentro do app do Claude.

## Estrutura

```
index.html         a página inteira: HTML, CSS e JavaScript (com o script do PowerShell embutido)
docs/imagens/      captura de tela
CHANGELOG.md       o que mudou em cada versão
CONTRIBUTING.md    como contribuir e testar
CODE_OF_CONDUCT.md código de conduta
.github/           modelos de issue e pull request
LICENSE            licença MIT
```

## Desenvolvimento

Edite o `index.html` e publique uma nova versão do artefato. Não há build nem dependências.

## Licença

[MIT](LICENSE) © 2026 Caio Victor Santos.

Veja também: [CHANGELOG](CHANGELOG.md) · [Como contribuir](CONTRIBUTING.md) · [Código de conduta](CODE_OF_CONDUCT.md)
