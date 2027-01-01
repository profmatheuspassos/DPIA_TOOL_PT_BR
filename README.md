# Enterprise DPIA Tool

Aplicação web em português do Brasil para a triagem preliminar de Avaliações de Impacto sobre a Proteção de Dados (*Data Protection Impact Assessment*, DPIA). A ferramenta ajuda a identificar riscos aos direitos e às liberdades dos titulares, documentar controles e avaliar se uma DPIA é indicada no contexto do GDPR (Regulamento Geral sobre a Proteção de Dados da União Europeia).

**Disponível também:** [versão em inglês](https://github.com/profmatheuspassos/DPIA_TOOL_EN).

<!--
## Captura de tela

![Interface de triagem de DPIA em português](docs/screenshots/dpia-tool-pt-br.png)
-->

## Como usar

1. Em **Nova Avaliação**, preencha os dados do projeto, a finalidade, a base legal e o prazo de retenção. Informe as categorias de dados e titulares, a escala do tratamento, as transferências internacionais e os controles existentes. Você também pode partir de um dos modelos de cenário ou usar **Importar JSON** para reabrir uma avaliação exportada.
2. Selecione **Gerar Relatório DPIA** para consultar as classificações de risco inerente e residual, os critérios acionados e a indicação de obrigatoriedade. O relatório apresenta recomendações priorizadas que podem ser marcadas como concluídas.
3. No relatório, use **Baixar PDF** para gerar um arquivo diretamente ou **Imprimir / PDF** para abrir a impressão do navegador. Use **Copiar Markdown** para copiar um resumo ou **Exportar JSON** para guardar uma cópia que pode ser reimportada.
4. Em **Registro de DPIAs**, pesquise e filtre avaliações pelo risco residual. Abra um relatório para consultá-lo ou use **Editar / Reavaliar** para atualizar os dados e recalcular o resultado.

Na primeira execução, o registro inclui exemplos de crédito com IA, ponto biométrico e eventos B2B.

## Como a triagem funciona

O motor soma pesos dos fatores informados para calcular o risco inerente. Cada controle existente marcado reduz a pontuação em um ponto, até o limite de cinco pontos de mitigação. A pontuação residual tem piso zero.

| Pontuação | Classificação |
| --- | --- |
| 0–3 | Baixo risco |
| 4–8 | Médio risco |
| 9 ou mais | Alto risco |

Combinações críticas podem elevar a classificação para alto risco abaixo do limiar de nove pontos. A aplicação avalia separadamente a indicação de obrigatoriedade de DPIA. Para isso, usa gatilhos inspirados no art. 35(3) do GDPR e sinaliza obrigatoriedade quando dois ou mais dos nove critérios do WP248 rev.01 são acionados. Os pesos e as faixas são definidos pela aplicação. [Lógica de risco](utils/riskLogic.ts)

Use o resultado como ponto de partida para uma análise contextual pelo responsável pelo tratamento. A seção **Critérios GDPR Art. 35** reúne os nove critérios de triagem e as bases legais do art. 6(1). [GDPR no EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=pt) · [Diretrizes WP248 rev.01](https://ec.europa.eu/newsroom/article29/items/611236)

## Armazenamento e portabilidade

Os cálculos são feitos no próprio navegador. O rascunho e as avaliações ficam no `localStorage`, vinculado ao perfil do navegador e ao endereço usado para acessar a aplicação. A limpeza dos dados do site pode apagar esses registros. Exporte cada avaliação em JSON para recuperá-la em outro navegador ou dispositivo. A página carrega fontes do Google Fonts.

## Executar localmente

Instale Git, Node.js 24 LTS e Bun. O Bun instala as dependências a partir do `bun.lock`.

```bash
git clone https://github.com/profmatheuspassos/DPIA_TOOL_PT_BR.git
cd DPIA_TOOL_PT_BR
bun install --frozen-lockfile
bun run dev
```

Abra [http://localhost:3000](http://localhost:3000).

Gere o build e inicie a prévia local com os comandos abaixo.

```bash
bun run build
bun run preview
```

O build gera os arquivos estáticos em `dist/`. O Vite indica no terminal o endereço da prévia.

## Estrutura do projeto

A interface usa React, TypeScript e Tailwind CSS. O Vite executa o ambiente de desenvolvimento e gera o build. A biblioteca jsPDF gera o PDF no navegador.

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| [`App.tsx`](App.tsx) | Navegação, estado da aplicação e armazenamento local. |
| [`components/`](components/) | Formulário, registro de avaliações, relatório e consulta à metodologia. |
| [`utils/riskLogic.ts`](utils/riskLogic.ts) | Pontuação, critérios, recomendações, modelos e leitura de JSON. |
| [`utils/pdfExport.ts`](utils/pdfExport.ts) | Geração do relatório em PDF. |
| [`types.ts`](types.ts) | Tipos do formulário, dos resultados e dos registros. |

## Licença

O código é disponibilizado sob a [licença MIT](LICENSE).
