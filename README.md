# Gestão de Carreira — Docentes e TAEs (PROGESP / UFFS)

Aplicação web **100% local (client-side)** em arquivo único HTML para apoio às rotinas da Divisão de Avaliação e Carreira (DAC/SEACAR) da Pró-Reitoria de Gestão de Pessoas (PROGESP) da Universidade Federal da Fronteira Sul (UFFS).

Todo o processamento das planilhas e geração de documentos ocorre diretamente no navegador do usuário, sem envio de dados para servidores externos.

---

## Principais Funcionalidades

### 1. Gestão de Duas Carreiras em Interface Unificada
- **Docentes (Lei nº 12.772/2012):** Progressão/Promoção, Retribuição por Titulação (RT) e Controle de Ciclos Avaliativos.
- **TAEs (Lei nº 11.091/2005 e Lei nº 15.141/2025):** Progressão por Mérito Profissional, Incentivo à Qualificação (IQ) e Reconhecimento de Saberes e Competências (RSC-PCCTAE).

### 2. Importação de Bases e Integração Automática
- **Leitura direta de pasta** (via File System Access API em Chrome/Edge) ou seleção múltipla manual de arquivos (`.xls`, `.xlsx`, `.csv`).
- Reconhecimento automático das planilhas:
  - `Base de Servidores — Docentes`
  - `Base de Servidores — Taes`
  - `Dados Servidores` (complementa e corrige automaticamente `CLASSE FUNCIONAL`, última progressão, ingresso SPF e titulação dos Docentes).
- **Planilha de Acompanhamento das Avaliações (Docentes)** (`.xls`, `.xlsx`, `.ods`, `.csv`), cruzada automaticamente por SIAPE/Nome com os ciclos avaliativos (padrão aba `AVALIAÇÃO_Portaria 797_2014`).

### 3. Tratamento Inteligente da Data de Exercício
O sistema resolve divergências de relatórios do SIGRH (como casos de redistribuição e mudança de carreira docente em `01/03/2013`) utilizando uma ordem de prioridade:
1. **Correção manual persistida** (botão `✎` na coluna `Data Exerc.`, salva em `localStorage` e incluída no backup `.json`);
2. **Planilha de Avaliações** (para Docentes, quando disponível);
3. **Base do SIGRH** como fallback.

Na tabela de Progressão são exibidos alertas visuais discretos:
- `● manual` — data corrigida manualmente;
- `● aval.` — data obtida da planilha de Avaliações;
- `⚠ div.` — divergência entre SIGRH e planilha de Avaliações;
- `⚠ ≤2013` — docente com data do SIGRH anterior ou igual a `01/03/2013` (verificar enquadramento da Lei nº 12.772/2012).

### 4. Progressão e Promoção
- Cálculo automático de interstícios (24 meses para Docentes / 12 meses para TAEs, configuráveis na interface) e previsão de vigência.
- Desconto de afastamentos **por quantidade de dias ou por períodos (datas)**, com regra automática para licença por motivo de doença em pessoa da família (computa apenas o excedente a 30 dias em cada período de 12 meses).
- Suporte à data de banca para Professor Titular, filtros por status (Aptos, Aptos sem parecer emitido, Vencendo em até 90 dias, Prontos sem doutorado) e busca por nome/SIAPE.
- Preenchimento de nº de processo em lote com máscara automática (`23205.000000/0000-00`).

### 5. Retribuição por Titulação (RT), Incentivo à Qualificação (IQ) e RSC-PCCTAE
- **RT (F9858)** e **IQ (F9941):** busca rápida na base carregada, preenchimento automático de dados, validação de campos pendentes e geração de parecer pronto para colar no SIPAC e portaria.
- **RSC-PCCTAE:** leitura de **Parecer da CRSC em PDF** (com fallback automático de OCR via Tesseract.js para PDFs escaneados), verificação de divergência de data de exercício (com opção de erro material sanável), estágio probatório e geração de parecer e portaria.

### 6. Controle de Ciclos Avaliativos (Docentes)
- Relatório mensal agrupado por Campus/Lotação com filtros de situação (pendentes/em avaliação, afastamentos/licenças ou todos).
- Consulta individual do histórico de ciclos por servidor.
- Exportação para Excel (`.xlsx`) e visualização para impressão/PDF.

### 7. Geração de Documentos, Painel e Backup
- **Pareceres:** cópia formatada para o editor do SIPAC, impressão/PDF ou download em HTML (individual ou `.zip` em lote).
- **Portarias individuais:** suporte a assinatura pelo titular ou **Substituto (em exercício)**, numeração sequencial automática, cópia para Word/LibreOffice e download em **`.docx`** (individual ou `.zip` em lote).
- **Painel de Prazos e Emitidos:** acompanhamento de documentos realizados, geração posterior de portarias a partir de pareceres já registrados, exportação em **CSV** e **Backup/Restauração (`.json`)** (incluindo emitidos e correções manuais de data de exercício).

---

## Como Usar

1. Baixe o arquivo `Automacao_SEACAR_v4.html`.
2. Abra-o diretamente em um navegador moderno (**Google Chrome** ou **Microsoft Edge** recomendados para o recurso de leitura direta de pasta).
3. Clique em **Escolher pasta…** (ou selecione os arquivos manualmente em **Selecionar arquivos…**) para carregar as planilhas do SIGRH/DAC.
4. Para Docentes, carregue também a **Planilha de Acompanhamento das Avaliações** para validação dos ciclos e cruzamento da data de exercício.

---

## Tecnologias Utilizadas

- HTML5, CSS3 (com suporte a tema claro/escuro) e JavaScript puro (Vanilla JS)
- [SheetJS (xlsx)](https://sheetjs.com/) — leitura e exportação de planilhas
- [JSZip](https://stuk.github.io/jszip/) — geração de arquivos `.docx` e compactação `.zip`
- [PDF.js](https://mozilla.github.io/pdf.js/) — extração de texto de pareceres em PDF
- [Tesseract.js](https://tesseract.projectnaptha.com/) — OCR sob demanda para PDFs escaneados no módulo RSC
- Web APIs: `localStorage`, `IndexedDB`, `File System Access API` e `Clipboard API`

---

## Privacidade e Armazenamento Local

- Os dados são processados exclusivamente no navegador do usuário.
- Informações sensíveis desnecessárias (como CPF e endereço) são ignoradas na importação.
- O cache das bases, o histórico de emitidos e as correções manuais de data de exercício ficam armazenados apenas no navegador local (`localStorage` / `IndexedDB`). Use o botão **Backup (.json)** regularmente para preservar seus registros.
