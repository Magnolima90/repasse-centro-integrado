# Repasse Centro Integrado

Ferramenta de repasse de turno do Centro Integrado da Redeprime. O operador cola as informações do turno e a página monta o relatório operacional.

## Como usar

1. Abra o `index.html` no navegador (Chrome ou Edge).
2. Preencha os campos à esquerda. Cada linha vira um item no relatório.
3. Use **Copiar para WhatsApp** para colar o repasse no grupo, ou **Imprimir / PDF** para gerar o arquivo.
4. **Novo relatório** limpa todos os campos.

Os dados ficam salvos só no navegador de quem está usando. Nada é enviado para servidor.

## Formatos que a página reconhece

| Campo | Exemplo |
| --- | --- |
| Ordens de serviço | `O.S: 4368 — Canal 14 (Álya Construtora) — Verificação técnica` |
| Bases e intercomunicador | `Juazeiro do Norte - O.S 4353` |
| Pontos offline | `Metrofor - TBM 02: O.S 4119` |
| Lembretes | primeira linha = título; blocos separados por linha em branco; datas `dd/mm/aaaa` ganham aviso de prazo |

## Versão compartilhada

Existe também uma versão ao vivo no Claude, em que todos da equipe editam o mesmo repasse ao mesmo tempo:
https://claude.ai/artifact/MRCcdJ4C6UXnp5ZtoDNhQz
