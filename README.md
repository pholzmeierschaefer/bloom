# Filtro de Bloom (Método 2 – Bloom, 1970)

**Disciplina:** Estruturas de Dados II (GEX1210) – UFFS Campus Chapecó
**Artigo:** Bloom, B. H. (1970). *Space/time trade-offs in hash coding with allowable errors*. Communications of the ACM, 13(7), 422–426.

## Integrantes
| Nome | Matrícula |
|---|---|
| Giovanni Timonez | ____ |
| Pedro Henrique Holzmeier Schaefer | ____ |
| Rafael Knebel | ____ |
| Verônica Martini | ____ |
| Vitor Lago | ____ |

## O que é
Estrutura probabilística para teste de pertencimento ("esta chave pertence ao conjunto?") usando apenas um vetor de bits e `d` endereços por chave gerados por hash.
Aceita uma taxa pequena e controlável de **falsos positivos** e **nunca** produz falso negativo.

## Dependências
- `gcc` com suporte a C11 (obrigatório) e `make` (opcional)
- Biblioteca padrão matemática (`-lm`, já incluída nos comandos abaixo)
- Apenas para regenerar os PDFs: `python3` com `pycairo`

## Como compilar, executar e testar (com `make`)
Execute todos os comandos na **raiz do projeto** (`bloom/`):

```bash
make               # compila tudo na pasta bin/
make teste         # executa os 10 testes de correção
make memoria       # executa os testes com AddressSanitizer + UBSan
make exemplo       # executa o exemplo passo a passo (24 bits, 3 hashes)
make experimento   # roda o experimento completo -> resultados/*.csv (~30 s)
make pdfs          # regenera docs/relatorio.pdf, docs/testes.pdf e docs/slides.pdf
make limpar        # apaga a pasta bin/
```

*(O comando `make pdfs` utiliza os arquivos de dados e saídas já presentes na pasta `resultados/`.)*

## Como compilar e executar sem `make` (direto com `gcc`)
Se não quiser usar o `Makefile`, rode na raiz do projeto:

```bash
mkdir -p bin resultados

# Compilar
gcc -Wall -Wextra -std=c11 -O2 -D_POSIX_C_SOURCE=200809L -Iinclude tests/teste_corretude.c src/filtro_bloom.c -o bin/teste_corretude -lm
gcc -Wall -Wextra -std=c11 -O2 -D_POSIX_C_SOURCE=200809L -Iinclude tests/exemplo.c src/filtro_bloom.c -o bin/exemplo -lm
gcc -Wall -Wextra -std=c11 -O2 -D_POSIX_C_SOURCE=200809L -Iinclude tests/experimento.c src/filtro_bloom.c -o bin/experimento -lm

# Executar
./bin/teste_corretude
./bin/exemplo
./bin/experimento

# Testes com detector de erros de memória (opcional)
gcc -Wall -Wextra -std=c11 -O2 -g -fsanitize=address,undefined -D_POSIX_C_SOURCE=200809L -Iinclude tests/teste_corretude.c src/filtro_bloom.c -o bin/teste_memoria -lm
./bin/teste_memoria
```

## Estrutura do projeto
| Arquivo | Conteúdo |
|---|---|
| `Makefile` | regras de compilação, testes, experimento e geração de PDFs |
| `include/filtro_bloom.h` | interface pública, invariantes (I1–I3) e correspondência com o artigo |
| `src/filtro_bloom.c` | implementação do núcleo em C (documentada por módulos e funções) |
| `tests/teste_corretude.c` | 10 testes automatizados (entradas inválidas, filtro vazio, repetidos, zero falsos negativos, saturação, fórmulas) |
| `tests/exemplo.c` | exemplo didático passo a passo (`N'' = 24`, `d = 3`) usado nos slides |
| `tests/experimento.c` | avaliação experimental ($\phi''$, $P''$, $T''$, espaço e tempo) e simulação da hifenização |
| `resultados/` | CSVs do experimento (`experimento.csv`, `hifenizacao.csv`) e saídas registradas dos testes |
| `docs/relatorio.pdf` | relatório técnico (3 páginas de conteúdo + 1 página de referências) |
| `docs/testes.pdf` | relatório detalhado de testes, verificação de memória e tabelas completas |
| `docs/slides.pdf` | 16 slides do seminário (um por página, com notas de fala) |
| `docs/*.py` | scripts em Python (`gerar_pdfs.py`, `gerar_testes.py`, `gerar_slides.py`, `pdf_base.py`) que geram os PDFs |

## Correspondência com o artigo
| Artigo (Bloom, 1970) | Código em C |
|---|---|
| Criação e liberação da área de hash | `filtro_criar`, `filtro_destruir` |
| Inserção (ligar $d$ bits) | `filtro_inserir` |
| Consulta (parar no primeiro bit 0) | `filtro_consultar` |
| $N''$ (total de bits) | `total_bits` |
| $d$ (endereços por mensagem) | `quantidade_hashes` |
| $n$ (mensagens inseridas) | `quantidade_inseridos` |
| $\phi'' = (1 - d/N'')^n$ | `filtro_phi_empirico` (medido) e `filtro_phi_teorico` (fórmula) |
| $P'' = (1 - \phi'')^d$ | `filtro_erro_teorico` |
| $T''$ (bits lidos até rejeitar) | argumento `bits_lidos` de `filtro_consultar` |
| Ponto ótimo ($\phi'' = 1/2$) | `filtro_criar_otimo` ($d = \lceil\log_2(1/P'')\rceil$, $N'' \approx 1{,}44\cdot n\cdot\log_2(1/P'')$) |

## Simplificações, diferenças em relação ao artigo e limitações conhecidas
- **Hash duplo:** os `d` endereços são gerados a partir de dois hashes não criptográficos (**FNV-1a** e **DJB2** com mistura final) pela fórmula `(h1 + i·passo) mod N''` (com `passo >= 1`), em vez de `d` funções independentes; por isso os hashes não resistem a entradas adversárias.
- **Colisões internas de endereços:** no artigo original os `d` endereços de uma mensagem são estritamente distintos; aqui, duas iterações podem apontar para o mesmo bit (especialmente se `d > N''`).
- **Formato das chaves e limites:** chaves são strings C terminadas em `'\0'` (a chave vazia `""` é válida; ponteiro `NULL` é recusado), em vez de blocos binários de `b` bits. `filtro_criar` exige `total_bits >= 1` e `quantidade_hashes >= 1`; `filtro_criar_otimo` exige `n >= 1`, `0.0 < taxa_erro_permitida < 1.0` (recusando `NaN`/`±Inf`) e dimensões que caibam em `size_t` e na memória disponível.
- **Dimensionamento ótimo fixo ($\phi'' = 1/2$):** `filtro_criar_otimo` escolhe automaticamente o ponto ótimo do artigo ($T'' \approx 2$), sem expor a escolha de um $T''$ arbitrário (Eq. 21); para dimensões livres, usa-se `filtro_criar`.
- **Escopo do artigo:** o Método 1 do artigo não foi implementado (apenas comparado analiticamente). Não há operação de remoção de chaves nem redimensionamento dinâmico.
- **Simulação da aplicação:** o "dicionário em disco" da hifenização (Seção 7 do artigo) é simulado somando as 50.000 exceções reais às palavras regulares aceitas por falso positivo.
- **Medições de tempo:** os tempos em nanossegundos dependem da máquina, do compilador e da hierarquia de cache, não comprovando complexidade assintótica por si sós.

## Uso de IA
Um assistente de IA foi utilizado, a pedido do grupo, como apoio para estruturar, simplificar e comentar o código, os testes, o experimento e os PDFs.
Todos os programas foram compilados e executados localmente, conferindo os testes e a aderência dos resultados às fórmulas do artigo.
