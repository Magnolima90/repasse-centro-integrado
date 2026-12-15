# Repasse Centro Integrado

Ferramenta de repasse de turno do Centro Integrado da Redeprime. O operador lança as informações do turno e a página monta o Relatório Operacional no padrão institucional (A4, cabeçalho com logotipo, barras vermelhas por seção, rodapé com endereço e numeração de páginas).

## Como usar

1. Abra o `index.html` no navegador (Chrome ou Edge).
2. Preencha as seções à esquerda (01 a 11). Cada linha vira um item no relatório. O.S. e pendências também têm formulário com **Adicionar / Editar / Excluir**.
3. Acompanhe os indicadores no topo do editor e a **visualização prévia A4** à direita (no celular, aba **Relatório**).
4. **Gerar PDF** abre a impressão já com o nome do arquivo: escolha "Salvar como PDF". **Imprimir** envia direto para a impressora.
5. **Copiar para WhatsApp** copia o repasse em texto.
6. **Histórico** lista os repasses salvos: pesquise por base, nº da O.S., cliente ou nome; filtre por data e turno; **Abrir** carrega o repasse para consultar ou editar.
7. **Novo relatório** guarda o atual no Histórico e limpa os campos.

Os dados ficam salvos só no navegador de quem está usando (rascunho no `localStorage`, histórico no IndexedDB). Nada é enviado para servidor. Use **Histórico → Exportar backup** para guardar uma cópia `.json` e **Importar backup** para levá-la a outro computador.

## Indicadores (calculados automaticamente)

| Indicador | Origem |
| --- | --- |
| O.S. em aberto | linhas de O.S. cujo status não é Concluída / Finalizada / Fechada / Cancelada |
| Pontos offline | "Permanecem offline" |
| Instáveis à noite | "Perdem conexão no período noturno" |
| Alertas, Pendências, Demandas concluídas | uma linha = um item |

Linhas que começam com "Nenhum" / "Nenhuma" (ex.: `Nenhum ponto`) aparecem no relatório, mas não contam nos indicadores.

## Formatos que a página reconhece

| Campo | Exemplo |
| --- | --- |
| Ordens de serviço | `O.S 4670 \| 13006 \| Plataforma Móvel \| Transnordestina Logistica S.A \| Verificação Técnica \| Em aberto` (O.S · Conta · Local · Cliente · Tipo · Status). Colunas copiadas de planilha (tabulação) também funcionam. O formato antigo `O.S: 4368 — Canal 14 (Álya Construtora) — Verificação técnica` continua aceito |
| Pendências imediatas | `TSLA - Canteiro BR 020: Bullets 03 e 04 offline \| Resp.: Fabiano \| Situação: Em andamento` (responsável e situação são opcionais) |
| Bases e intercomunicador (pendentes) | `Juazeiro do Norte - O.S 4353` |
| Bases e intercomunicador (finalizadas) | uma por linha, ou só a quantidade (`14`) |
| Pontos offline | `Metrofor - TBM 02: O.S 4119` |
| Lembretes | primeira linha = título; blocos separados por linha em branco; datas `dd/mm/aaaa` ganham aviso de prazo |

## Versão compartilhada

Existe também uma versão ao vivo no Claude, em que todos da equipe editam o mesmo repasse ao mesmo tempo:
https://claude.ai/artifact/MRCcdJ4C6UXnp5ZtoDNhQz

O mesmo `index.html` funciona nos dois modos. No modo ao vivo, os botões de PDF/Imprimir dão lugar a **Baixar relatório** (arquivo para imprimir), e o Histórico é guardado no navegador de cada pessoa.
