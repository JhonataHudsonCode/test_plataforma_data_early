# Validações da tela Softwares

`elementos_softwares.yml` mantém o catálogo de seletores, rótulos e tipos dos componentes. A classe `SoftwaresPage` carrega esse catálogo, resolve os locators do Playwright e centraliza as asserções de visibilidade.

O script `mapear-elementos.js`, executado no Console do navegador, acumula os elementos clicados no formato YAML `locator`, `text` e `type`. Cada nome é uma chave na raiz, sem `pagina` ou `elementos`; o nome sugerido começa pela tag HTML e inclui o texto visível quando houver (por exemplo, `buttonGerarNovamente`). Os blocos são separados por uma linha em branco. A cada seleção, ele copia o YAML completo atualizado para a área de transferência. Ao executar `pararMapeamento()`, encerra a seleção e baixa quatro arquivos gerados da mesma lista: `mapeamento.yml`, `elementos_assertions.txt`, `instancias_assertions.txt` e `validadores_pagina.js`. O último contém validação da rota e título capturados ao iniciar, um método `isVisible()` por componente e `validarPagina()` para validar a tela inteira. Execute `baixarArquivosMapeamento()` para baixar os quatro sem encerrar ou `baixarMapeamentoYaml()` para baixar apenas o YAML.

Na geração do XPath, o script prioriza a primeira classe do elemento no padrão styled-components, por exemplo `sc-fdsfewf`, e usa `contains(@class, ...)`. Se o elemento não tiver classe, ancora no ancestral com classe mais próximo e continua com `//` até o elemento. O texto restante pode complementar o seletor com `contains(normalize-space(.), ...)`. O locator é salvo diretamente como `//...`, sem prefixo `xpath=` nem agrupamento extra.

Para uma `div` que contenha `ul > li`, o texto dos itens da lista é removido dos campos `text` e do nome sugerido. Nessa situação, o locator prioriza `contains(@class, ...)` usando apenas a primeira classe do atributo `class` e combina o texto restante quando ele existir.

No projeto Playwright que executa os testes, instale `yaml` caso ainda não esteja disponível:

```bash
npm install --save-dev yaml
```

Exemplo de uso em um teste Playwright:

```js
import { test } from '@playwright/test';
import { SoftwaresPage } from './softwares.page.js';

test('exibe os componentes da tela Softwares', async ({ page }) => {
  const softwares = new SoftwaresPage(page);
  await page.goto('/softwares');
  await softwares.validarElementosVisiveis();
});
```

Para validar um subconjunto, passe as chaves do YAML:

```js
await softwares.validarElementosVisiveis([
  'hosts_monitorados',
  'visao_geral_dos_softwares',
  'grafico_visao_geral',
]);
```

Os seletores de classes `.sc-*` e posições `nth` foram transcritos dos `expect` da imagem. Eles podem precisar de atualização se a estrutura ou a ordem dos componentes da aplicação mudar.
