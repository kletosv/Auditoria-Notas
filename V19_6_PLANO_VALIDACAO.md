# Robô Formiga V19.6 — candidata a testes

## Estado
Branch de desenvolvimento isolada. **Não homologada.** A branch `main` permanece preservada.

## Alterações desta rodada
- Identificador `ocorrencia_id` para distinguir pares de retificação do mesmo edital/matrícula/exercício.
- Chave primária do SQLite compatível com múltiplas ocorrências. O esquema anterior é renomeado para `retificacoes_controladas_legacy_v195` antes da migração; realizar backup do SQLite antes de executar.
- Eventos do histórico passam a considerar o identificador da ocorrência.
- Página sem texto extraível passa a ser registrada como cobertura incompleta sem interromper as demais páginas.
- Textos da interface atualizados para deixar claro que a V19.6 é candidata a testes.

## Limites e pendências
- **Não houve testes com os PDFs reais nem homologação documental.**
- A retomada entre reinicializações do Streamlit Cloud ainda depende de armazenamento persistente e deve ser redesenhada.
- A versão do motor invalida e limpa tabelas derivadas na primeira conexão após mudança de versão; faça backup do banco antes do primeiro uso.
- Não executar migração sobre banco de produção sem backup e validação.
- Revisar os casos de regressão DOE 11.575/2024 Edital 44/2024, DOE 11.960/2025 Edital 58/SED/2025 e DOE 11.883/2025.
- Não converter códigos Cxxx em notas; não equiparar média de triênio à nota anual.
- Não concluir vigência, elegibilidade, vínculo ou ausência de ato posterior a partir da extração.
- Não publicar PDFs nominais ou Base Geral no GitHub público.
- Nenhum arquivo legado foi excluído nesta rodada.

## Próximos passos
1. Compilar e testar os módulos em ambiente isolado.
2. Executar testes de regressão com PDFs e Base Geral autorizados.
3. Validar todas as seis abas e a rastreabilidade por ocorrência.
4. Só então propor limpeza de arquivos e eventual integração à main, mediante autorização expressa.


## Revisão cirúrgica do relatório (19) — 04/12/2026
O Excel exportado da V19.6 foi inspecionado diretamente:
- CONSOLIDADO: 5.169 linhas, 1.091 matrículas, 1.026 exercícios indeterminados.
- 92 IDs repetidos, sendo 86 associados a notas publicadas diferentes; investigar se são agregações do mesmo evento, não presumir duplicidade de atos.
- RETIFICAÇÕES: 1.406 linhas; 555 com campo "SEM ALTERAÇÃO IDENTIFICADA" apesar de situação anterior genérica de "ALTERAÇÃO IDENTIFICADA"; 632 com exercício indeterminado.
- ONDE CONSTA E PASSE A CONSTAR: 68 linhas.
- TORNAR SEM EFEITO: 6 linhas, DOE 11.883.
- INCLUSÕES: 979 linhas; HISTÓRICO POR MATRÍCULA: 1.091 linhas.

Correções pontuais no relatório:
1. Removida expansão cartesiana de notas e códigos no CONSOLIDADO. Quando múltiplos valores coexistem, ficam na mesma linha e recebem alerta de vínculo não comprovado.
2. Situação das retificações passa a diferenciar par localizado sem alteração textual identificada de alteração textual detectada.

**Não atribuir a contagem de 92 IDs repetidos a defeito do identificador sem confrontar as linhas de origem**: o código de relatório replicava o mesmo ID ao desagregar valores agregados. A alteração elimina essa multiplicação, mas não comprova a correção da associação inicial de valores.

**Limites**: sem PDFs originais, Base Geral original, banco SQLite do processamento e execução dos testes de regressão, não há confirmação de exatidão documental, cobertura, homologação nem garantia de que a branch está pronta para uso operacional.
