# Sistema de Fichas · Relatório de Gestão 2026 · Sebrae/CE

Guia para entender, usar e replicar o sistema de coleta de informações do Relatório de Gestão (RG) 2026. Versão 1.

## 1. Objetivo

O sistema reúne em um só lugar o preenchimento, o envio, a conferência e a aprovação das fichas que alimentam o RG 2026. Ele segue o fluxo de elaboração e as fichas definidas no modelo do relatório, em conformidade com a IN-TCU nº 104/2026, que prevê a publicação até 31/03/2027.

## 2. Quem usa

| Perfil | O que faz |
|---|---|
| Escritório regional (12) | Preenche a Ficha A e a envia à UIEO |
| Unidade guardiã do eixo (6) | Confere o bloco do seu eixo nas fichas A, preenche a Ficha B e a envia à UIEO |
| UAF e demais áreas estaduais | Preenchem a Ficha C (UAF: modelo próprio; demais: ficha geral) |
| UIEO | Confere o Raio-X e as fichas completas, aprova ou devolve, acompanha o painel e exporta CSV |

Na versão 1, o perfil é escolhido ao abrir a ficha e fica guardado no navegador. Quem salva, envia, aprova ou devolve fica registrado em cada ficha.

## 3. Telas (rotas)

| Rota | Tela |
|---|---|
| `#inicio` | Página inicial, resumo do andamento e escolha da visão |
| `#regional` | Visão regional: cartões dos 12 escritórios |
| `#estadual` | Visão estadual: 6 eixos, UAF, demais áreas e cadastro de nova área |
| `#painel` | Painel da UIEO, com situação de todas as fichas e exportação CSV |
| `#er-<id>` | Ficha A de um escritório |
| `#g-<eixo>` | Ficha B de um eixo (AN, CE, IN, RA, CP, TO) |
| `#c-<id>` | Ficha C de uma área (`uaf` ou sigla cadastrada) |

## 4. Fichas

### Ficha A · Escritório regional
1. **Identificação:** nº de municípios, data de extração, responsável, lista de municípios.
2. **Raio-X do Território:** 14 indicadores comuns (base empresarial, clientes presencial e digital, empresas por porte, atendimentos, recorrência, REB, recursos aplicados, novos clientes). Valor 2026, 2025, variação automática, fonte e observação.
3. **Blocos dos eixos:** indicadores de 5 eixos (AN, CE, IN, RA, CP), com 2026, 2025, fonte, evidência e "não se aplica".
4. **Destaques:** até três, com realização, porquê, resultados, eixo, evidência e autorização de uso de imagem.
5. **Conferência:** Raio-X e ficha completa pela UIEO; cada bloco de eixo pela sua guardiã.

### Ficha B · Unidade guardiã
1. Identificação. 2. Controle de recebimento dos blocos dos 12 escritórios. 3. Consolidação dos indicadores (regra, meta, soma dos escritórios, painel estadual, diferença com justificativa, % de execução, 2025, 2024, maior e menor escritório). 4. Programas e iniciativas 2026. 5. Análise do eixo (resposta à pergunta-guia, contexto, diferenças entre territórios, desafios, redirecionamentos 2027, compromissos de 2025 e riscos, destaques, execução financeira). 6. Conferência pela UIEO.

| Eixo | Sigla | Guardiã |
|---|---|---|
| Ambiente de Negócios | AN | UAIPP |
| Cultura Empreendedora | CE | UCE |
| Rede dos Ecossistemas de Inovação | IN | UGAI |
| Rede de Atendimento | RA | UGC |
| Competitividade Empresarial | CP | UCN |
| Transformação Organizacional | TO | UGPCO, com apoio da UIEO (sem blocos regionais) |

### Ficha C · UAF e demais áreas
- **UAF (13 partes):** identificação; visão geral orçamentária e financeira; arrecadação por fonte; execução orçamentária (por natureza, por eixo, limites); custos e economicidade por eixo; repasses; rateio; licitações e contratos; patrimônio e sustentabilidade; demonstrações contábeis e auditoria independente; riscos e perspectivas; dados abertos; outras informações. Colunas calculadas: % realizado, custo por cliente, variação.
- **Ficha geral (10 partes):** identificação; papel da área; principais entregas; indicadores e metas; resultados; metas não alcançadas ou superadas; aprendizados, riscos e perspectivas; destaques; itens de transparência da IN; outras informações.

## 5. Situação das fichas

`Não iniciada → Em preenchimento → Enviada → Aprovada`, ou `Enviada → Devolvida → (corrige) → Enviada`.

- Só é possível enviar com os campos obrigatórios completos; o sistema lista o que falta.
- Ficha enviada fica bloqueada. A edição volta a abrir se houver devolução.
- Devolver exige escrever as pendências.
- Na Ficha A, a ficha completa só pode ser aprovada depois de aprovados o Raio-X e os 5 blocos.

## 6. Dados

Banco do próprio artifact, em três coleções: `fichasA/<escritório>`, `fichasB/<eixo>` e `fichasC/<área>`. Cada documento guarda os campos preenchidos, `status`, `envio` (data, autor, versão), `conf` (conferências) e `atualizadoEm`/`atualizadoPor`. O salvamento é automático, cerca de 1 segundo após a digitação.

**Fora do Claude (GitHub Pages):** sem o banco do artifact, o sistema entra em modo de demonstração e grava as mesmas coleções no `localStorage` do navegador (chaves `rg26local:fichasA`, `rg26local:fichasB` e `rg26local:fichasC`). Os dados ficam só naquele navegador e não chegam à UIEO.

**Exportação (painel da UIEO):** três CSVs em UTF-8 com separador `;` — escritórios, guardiãs e áreas estaduais.

## 7. Identidade visual

Segue a paleta e a tipografia do Manual de Governança do Audiovisual do Sebrae/CE. Fonte Alegreya Sans em todo o sistema. Cores: azul Sebrae #1F2BFF, azul escuro #0A2FC8, céu #40BAFF, fundo #F5FAFF, superfície clara #EDF5FF, linhas #CFE2F6 e rodapé #0B1A6B. Barra superior em degradê azul com a marca textual "Sebrae/CE" e abas em pílula; capa azul na página inicial; cartões brancos com filete céu; rodapé institucional com coordenação (UIEO) e base normativa. Tema sempre claro. No celular, as abas rolam na horizontal, os campos ficam em uma coluna e as tabelas rolam dentro do próprio quadro.

## 8. Como replicar

1. **Mesmo sistema para outro ciclo:** peça ao autor para compartilhar o artifact como Editor, ou duplique-o e troque o ano, os indicadores e os programas nas listas `EIXOS`, `RAIOX`, `UAF_S` e `GEN_S` no início do script.
2. **Do zero, com o Claude:** abra uma conversa no Claude e use o pedido abaixo, anexando este guia e as fichas em PDF.

> Crie uma página (artifact) com banco de dados, identificação de usuário e download, seguindo o guia anexo "Sistema de Fichas · RG 2026". Mantenha as rotas da seção 3, as fichas A, B e C da seção 4, o fluxo de situação da seção 5, as coleções e a exportação CSV da seção 6 e o visual da seção 7. Os indicadores e programas devem ficar em listas no início do código, para facilitar a atualização.

3. **Testar antes de abrir para as áreas:** preencher uma Ficha A completa, enviar, conferir pela guardiã e pela UIEO, devolver uma vez e aprovar; conferir a soma na Ficha B e baixar os três CSVs.

## 9. Limitações da versão 1

- Perfil escolhido pela própria pessoa, sem controle de permissão por unidade.
- Ainda não testado pelas áreas em uso real.
- Sem anexos de arquivo: evidências entram como link ou descrição.
