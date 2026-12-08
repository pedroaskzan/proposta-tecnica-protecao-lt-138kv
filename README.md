# Proposta técnica de proteção – vão de LT 138 kV

Estudo de caso acadêmico que simula o trabalho de suporte a vendas em proteção e controle. A partir da especificação técnica pública de uma distribuidora, o projeto responde aos requisitos item a item numa matriz de conformidade, propõe a arquitetura de proteção do vão de linha, desenha o unifilar e calcula os ajustes de distância.

> **Aviso:** projeto acadêmico, sem vínculo com a Hitachi Energy nem com a Energisa. A especificação usada é um documento público, citado nas referências. Os parâmetros da linha e os ajustes são premissas didáticas, não de uma instalação real.
>
> **Uso de IA:** material feito com ajuda de IA (Claude, da Anthropic) na pesquisa, no resumo da especificação e nos cálculos. Todo o conteúdo foi revisado pelo autor.

## Conteúdo

| Arquivo | O que é |
| --- | --- |
| `Planilha de Conformidade.xlsx` | Requisitos da especificação, com as colunas Atende?, Como e Observação |
| `Unifilar LT 138 kV.pdf` | Vão de LT 138 kV em barra principal e transferência, com o painel de proteção |
| `Ajustes de distancia LT 138 kV.xlsx` | Zonas Z1 a Z4, verificações de carga e diagrama R-X Mho × quadrilateral |

## Escopo e premissas

- **Especificação de referência:** ETU-147 da Energisa, que pede painel de LT de 138/88/69 kV com dois relés (principal e suplementar), com função 21/21N ou 87L.
- **Linha:** 138 kV, 40 km, z1 = 0,17 + j0,48 Ω/km e z0 = 0,45 + j1,60 Ω/km.
- **Rede:** linhas adjacentes de 25 e 60 km e carga máxima de 150 MVA.
- **Transformadores de instrumento:** TC 600-5 A e TPC 138 kV/√3 : 115 V/√3.
- **Arranjo:** barra principal e transferência, coerente com o comando "normalizar/transferir proteção" exigido no painel de LT.

## Solução proposta

- **Proteção principal:** RED670, com diferencial de linha (87L) por fibra óptica e distância (21) de retaguarda.
- **Proteção suplementar:** REL670, com distância (21/21N), direcional de terra (67N), religamento (79) e verificação de sincronismo (25).
- **Por que essa arquitetura:** usa dois princípios de medição diferentes, o que reduz falhas de modo comum. Também atende à exigência de uma única família de fabricante, com a mesma ferramenta de engenharia (PCM600) e os mesmos sobressalentes.

## Destaques

- **Conformidade:** os itens marcados como Parcial, A verificar ou Esclarecimento separam o que é premissa da proposta, o que depende de checagem interna (homologação do relé, relatórios de ensaio de tipo) e o que vira pergunta ao cliente.
- **Ajustes:** numa falta no meio da linha, a característica quadrilateral da Z1 cobre cerca de 30 Ω de resistência de falta, contra cerca de 8 Ω da Mho (aproximação no plano R-X).
- **Ferramentas:** Excel e Google Planilhas, AutoCAD.

## Próximos passos

- Configurar o REL670 no PCM600 com os ajustes da planilha.
- Validar os ajustes em simulação de faltas.

## Referências

1. ENERGISA. **ETU-147: especificação do sistema de proteção e controle**. Versão 0.0. nov. 2019. Disponível em: <https://energisa.com.br/sites/energisa/files/media/documents/2025-02/ETU-147%20-%20Especifica%c3%a7%c3%a3o%20sistema%20de%20prote%c3%a7%c3%a3o%20e%20controle.pdf>. Acesso em: 8 dez. 2026.
2. ENERGISA. **NDU 048.3: critérios para elaboração de projetos de subestações tipo Metropolitana**. Disponível em: <https://www.energisa.com.br/sites/energisa/files/media/documents/2025-02/NDU%20048.3%20-%20Crit%C3%A9rios%20para%20Elabora%C3%A7%C3%A3o%20de%20Projetos%20de%20Subesta%C3%A7%C3%B5es%20Tipo%20Metropolitana.pdf>. Acesso em: 8 dez. 2026.
3. HITACHI ENERGY. **Relion 670 series**. Disponível em: <https://www.hitachienergy.com/us/en/products-and-solutions/substation-automation-protection-and-control/products/protection-and-control/relion-product-family/relion-670-series>. Acesso em: 8 dez. 2026.
4. HITACHI ENERGY. **Release of PCM600 version 3.0**. 2023. Disponível em: <https://www.hitachienergy.com/news-and-events/product-releases/2023/03/release-of-pcm600-version-3-0>. Acesso em: 8 dez. 2026.
5. IBERDROLA. **Elementos de uma subestação elétrica**. Disponível em: <https://www.iberdrola.com/documents/20125/3027842/elementos-subestacion-electrica-PT.pdf>. Acesso em: 8 dez. 2026.
6. ANDRADE, L. D. **Especificação de equipamentos de um bay de entrada de uma subestação de 10/12,5 MVA – 138/13,8 kV**. Trabalho de Conclusão de Curso (Engenharia Elétrica) – Universidade Federal de Uberlândia, 2018. Disponível em: <https://repositorio.ufu.br/bitstream/123456789/23733/1/Especifica%c3%a7%c3%a3oEquipamentosBay.pdf>. Acesso em: 8 dez. 2026.
7. IEEE. **IEEE C37.2: Standard for Electrical Power System Device Function Numbers, Acronyms, and Contact Designations**.
8. IEC. **IEC 60255-21-1, IEC 60255-26 e IEC 60255-27**: ensaios de relés de medição e equipamentos de proteção.
9. IEC. **IEC 61850**: communication networks and systems for power utility automation.

## Autor

Pedro Augusto dos Santos Kzan – Engenharia Elétrica, EESC-USP · [LinkedIn](https://linkedin.com/in/pedro-kzan)
