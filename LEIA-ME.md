# Robô Formiga V19.5 — candidata a testes

## Objetivo
Ampliar a varredura de retificações para todos os PDFs processados (Diários principais, suplementos e extras), em vez de executar o leitor especializado somente quando o número do DOE é 11.575.

## Alterações
- `retificacoes_controladas.py`: mantém a varredura de pares textuais “Onde consta” / “Passe a constar” em todos os PDFs e corrige a associação da ocorrência à página PDF por posição absoluta no texto concatenado.
- A chave de deduplicação passa a considerar o hash do PDF e a posição da ocorrência, além da matrícula, edital e valores, para evitar colapsar ocorrências distintas.
- `engine.py`: chama o extrator em cada PDF e atualiza a versão do motor para reconstruir os dados derivados, evitando misturar resultados da lógica anterior.
- Mantém as seis abas e os outros módulos da V19.3.

## Limites e cautelas
- Esta é uma varredura de **candidatos**, não um extrator universal nem uma conclusão jurídica.
- O pareamento depende de texto extraível e de estrutura compatível com “Onde consta” / “Passe a constar”. Retificações com outros formatos, imagens escaneadas ou tabelas fragmentadas podem não ser detectadas.
- “Exercício” pode ficar `INDETERMINADO`; não atribuir valor a um ano sem evidência local suficiente.
- Não confirma vigência, efeito jurídico, vínculo funcional ou ausência de publicação posterior.
- A Base Geral não é alterada automaticamente.
- O caso de regressão do DOE 11.575 / Edital 44/2024 deve ser conferido após o processamento completo; o teste inicial encontrou outros editais nesse mesmo Diário, evidenciando que a cobertura anterior era estreita.

## Instalação
1. Faça uma cópia dos arquivos atuais do projeto.
2. Substitua os sete arquivos `.py` pelos arquivos deste pacote.
3. Mantenha o `requirements.txt` já usado pelo projeto.
4. Reprocesse os PDFs e a Base Geral para reconstruir os dados com a nova versão do motor.
5. Compare a aba RETIFICAÇÕES com os Diários fonte antes de qualquer uso operacional.

## Testes realizados nesta preparação
- Compilação sintática dos módulos Python: aprovada.
- Revisão estática da correção de página e da chave de deduplicação.
- Esta preparação não executou a varredura completa dos 47 PDFs. Não homologada; cobertura, falsos positivos/negativos e resultados precisam de validação documental.
