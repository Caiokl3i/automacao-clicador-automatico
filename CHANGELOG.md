# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), versões em
[Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Não lançado]

### Corrigido
- A próxima repetição começava logo após o último passo, esperando só o intervalo entre
  cliques. Novo campo "Entre repetições (s)" define a pausa entre uma rodada e outra, com
  contagem regressiva na tela. Presets antigos usam o valor da espera inicial.

## [1.0.0] - 2026-12-10

### Adicionado
- Captura de pontos da tela (contagem de 3 s ou Ctrl+Shift+X) e inclusão manual.
- Sequência de cliques com espera inicial, intervalo e repetições.
- "Clicar e escrever", com textos que alternam a cada rodada.
- Presets com cor, duplicação e exclusão, salvos em `clicador-automatico.json`.
- Parada de emergência com Esc ou Ctrl+Shift+Q, mesmo com a janela minimizada.

### Observações
- O histórico do git foi organizado por etapa quando o projeto foi publicado.

[1.0.0]: https://github.com/Caiokl3i/automacao-clicador-automatico/releases/tag/v1.0.0
