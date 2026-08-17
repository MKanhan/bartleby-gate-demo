# bartleby-gate-demo

Repositório de demonstração do **[Bartleby LGPD gate](https://github.com/MKanhan/bartleby-LGPD)**
rodando em um pull request. O código do agente é a fixture fictícia **ACME Seguros** (sem dados
reais).

O workflow `.github/workflows/lgpd-gate.yml` roda a cada PR: varre o código, detecta tratamento de
dados pessoais e **reprova** quando o pior risco atinge `alto`, anotando cada achado na linha exata
via SARIF (GitHub code-scanning).

Veja o PR aberto para o gate em ação.
