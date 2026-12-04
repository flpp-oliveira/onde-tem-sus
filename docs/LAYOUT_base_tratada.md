# Base tratada — colunas de `base_tratada_202606.csv`

Um estabelecimento por linha: **108.558 linhas** e **25 colunas**, da competência
06/2026 do CNES. O recorte é o do mapa: ativo, com atendimento pelo SUS,
assistencial e com coordenada dentro do Brasil.

- **Formato:** CSV em UTF-8 (com BOM), separado por ponto e vírgula, com cabeçalho.
- **Ordem:** UF, município e código CNES.
- **Origem:** gerada por `python trata_cnes.py 202606` a partir da base oficial
  descrita em [`FICHA_DE_CITACAO.md`](FICHA_DE_CITACAO.md).
- **Códigos são texto:** `cnes`, `tipo_codigo`, `cep` e `municipio_codigo` podem
  começar com zero. Ao abrir numa planilha, importe essas colunas como texto.

| # | Coluna | O que é |
|---:|---|---|
| 1 | `cnes` | código do estabelecimento no CNES, 7 dígitos; não se repete |
| 2 | `nome_fantasia` | nome fantasia declarado, sem CPF (ver abaixo) |
| 3 | `razao_social` | razão social declarada, sem CPF (ver abaixo) |
| 4 | `tipo_codigo` | código do tipo de unidade |
| 5 | `tipo` | descrição do tipo de unidade (28 tipos) |
| 6 | `natureza_juridica_codigo` | código da natureza jurídica |
| 7 | `esfera` | `Administração pública` (natureza jurídica 1xxx) ou `Privada conveniada` (as demais) |
| 8 | `turno` | turno de atendimento declarado |
| 9 | `logradouro` | logradouro declarado |
| 10 | `numero` | número declarado, inclusive `S/N` |
| 11 | `complemento` | complemento; vazio quando não declarado |
| 12 | `cep` | CEP, só os dígitos |
| 13 | `telefone` | telefone como declarado; vazio quando não há |
| 14 | `bairro` | bairro depois da consolidação de grafias |
| 15 | `bairro_origem` | bairro como está no CNES |
| 16 | `bairro_tratamento` | regra que mudou o bairro: `abreviatura` ou `grafia`; vazio quando não mudou |
| 17 | `municipio_codigo` | código do município gestor, 6 dígitos |
| 18 | `municipio` | nome do município na grafia do IBGE |
| 19 | `municipio_origem` | nome do município como está no CNES |
| 20 | `uf` | sigla da unidade da Federação |
| 21 | `latitude` | latitude declarada no CNES, em graus decimais, 5 casas |
| 22 | `longitude` | longitude declarada no CNES, em graus decimais, 5 casas |
| 23 | `leitos_sus` | leitos que atendem pelo SUS; `0` quando há leito e nenhum é do SUS, vazio quando não há leito |
| 24 | `qtd_servicos` | quantidade de serviços especializados declarados |
| 25 | `servicos` | os serviços especializados, separados por `; ` |

**CPF.** A razão social de microempreendedor individual traz o CPF da pessoa junto
do nome, e o CNES a publica assim. Na publicação o número foi retirado dos nomes de
39 estabelecimentos (38 em `razao_social`, 2 em `nome_fantasia`, um deles nos dois);
o resto do nome ficou como está na fonte, inclusive o nome civil do titular quando o
estabelecimento é de pessoa física ou de empresário individual.

**Coordenadas.** São as declaradas no CNES. As correções feitas a partir de reports
(`insumos/correcoes.csv`) entram só no site, e não nesta base.
