# Flow corp. Brasil

Versão do site institucional da FlowCorp construída com React, TypeScript e Vite. Este repositório reúne a apresentação dos serviços e páginas dedicadas a SelfBrain, GaiaLink e DataDoc.

## Executar localmente

Com Node.js e npm instalados:

```bash
npm install
npm run dev
```

Abra o endereço local informado pelo Vite no terminal.

Para gerar e visualizar o build de produção:

```bash
npm run build
npm run preview
```

O build é gerado em `dist/`, seguindo a configuração padrão do Vite.

## Estrutura

| Arquivo ou diretório | Finalidade |
| --- | --- |
| `index.html` | Documento HTML e ponto de montagem da aplicação |
| `index.tsx` | Inicialização do React e seleção da página |
| `App.tsx` | Página institucional principal |
| `SupportPage.tsx` | Página do SelfBrain |
| `GaiaPage.tsx` | Página do GaiaLink |
| `DataDocPage.tsx` | Página do DataDoc |
| `components/` | Componentes reutilizáveis da interface |
| `contexts/LanguageContext` | Contexto de idioma e textos da interface |
| `index.css` | Estilos globais |
| `vite.config.ts` | Configuração de desenvolvimento e build |

## Navegação

O ponto de entrada seleciona as páginas pelo caminho da URL, pelo parâmetro `page` ou pelo fragmento:

- `/`: página principal;
- `/selfbrain`: SelfBrain;
- `/gaialink`: GaiaLink;
- `/datadoc`: DataDoc.

Por exemplo, `/?page=gaialink` também abre a página do GaiaLink. Em hospedagem estática, o acesso direto aos caminhos precisa encaminhar a navegação ao `index.html`.

## Observações

- A interface usa o CDN do Tailwind CSS e fontes externas; esses recursos dependem de conexão.
- Este código descreve uma interface web, não uma implementação completa dos serviços apresentados.
- Não inclua chaves privadas em variáveis incorporadas ao build do navegador. Revise a configuração do Vite antes de publicar qualquer integração que necessite de credenciais; segredos devem permanecer no servidor.
