# 🏛️ WebGL vs WebGPU: Benchmark de Renderização Arquitetônica de Larga Escala

Bancada de testes experimentais desenvolvida para o Trabalho de Conclusão de Curso (TCC) em Ciência da Computação **"WebGL e WebGPU em Renderização Arquitetônica de Larga Escala: Um Estudo Comparativo de Desempenho e Eficiência Energética"**. O projeto mede e compara, com dados reais, o desempenho gráfico, o uso de memória de vídeo e o consumo de energia entre as APIs **WebGL** e **WebGPU** na renderização de um modelo arquitetônico de larga escala no navegador.

**Pesquisador:** Victor Querino Martins
**Instituição:** UNESPAR — Universidade Estadual do Paraná (Campus Apucarana)
**Status:** TCC defendido e aprovado em dezembro de 2026.

![Bancada rodando o teste de 5.000 cópias (15.000 draw calls por quadro), modo WebGPU-RAW](img/bancada_n5000_15000_draw_calls.jpg)

*Bancada em execução: 5.000 cópias de um objeto (15.000 draw calls por quadro), modo WebGPU-RAW.*

---

## 🎯 Objetivo e Justificativa

Aplicações web de visualização arquitetônica, engenharia e maquetes virtuais (BIM) esbarram frequentemente num limite conhecido do WebGL: o custo de CPU por *Draw Call*. Antes de cada comando de desenho, o navegador precisa validar a máquina de estados ativa (*shader*, *buffers*, textura) — em cenas com muitos objetos, esse trabalho de validação pode dominar o tempo de quadro.

A **WebGPU** promete resolver isso com *pipelines* pré-compilados e validados uma única vez. Este projeto constrói um ambiente controlado e reprodutível para medir, na prática, se esse ganho teórico se converte em ganho real — e para **isolar quanto do desempenho observado vem da API e quanto vem da implementação da biblioteca** (Three.js) que a maioria das aplicações reais usa para acessá-la.

---

## 📌 Principais resultados

Resultados para um único equipamento (veja [Limitações](#-limitações)). Em todas as comparações, "diferença" é WebGPU em relação ao WebGL, dentro do mesmo grupo (Three.js ou RAW).

- **Draw calls (Three.js):** o WebGPU reduziu o tempo de quadro em 65% a 73% e a energia por quadro em 16% a 27% (N = 500 a 5000 cópias).
- **Draw calls (sem Three.js, modos RAW):** as duas APIs empataram (variação de até 0,5%). Nesse teste o limite do quadro foi a GPU, e não a CPU.
- **Textura (Three.js):** nos cenários A a C a diferença foi pequena (até cerca de 5% mais lento no WebGPU). No cenário D (396 texturas de 2K), o WebGPU ficou 187% mais lento, com picos de vários segundos.
- **Memória de vídeo:** o WebGPU alocou mais VRAM na maioria dos cenários.
- **Conclusão:** nenhuma das APIs vence em todos os cenários. A vantagem do WebGPU depende da carga e da camada de software usada para acessá-lo.

**Tempo de quadro médio nos testes de draw calls** (escala logarítmica; menor é melhor). Barras lisas: com Three.js. Barras hachuradas: modos RAW.

![Tempo de quadro médio por densidade de instâncias](img/tempo_quadro_draw_calls.jpg)

**Tempo de quadro médio nos cenários de textura** (menor é melhor). O cenário D é o teste de ruptura.

![Tempo de quadro médio por cenário de textura](img/tempo_quadro_texturas.jpg)

---

## 🔬 Metodologia

### Quatro modos de renderização

| Modo | O que é |
|---|---|
| **WebGL** | `THREE.WebGLRenderer`, *pipeline* completo de materiais PBR. |
| **WebGPU** | `THREE.WebGPURenderer`, mesmo *pipeline* de materiais — única variável independente em relação ao anterior. |
| **WebGL-RAW** | WebGL2 puro, sem Three.js, *shader* mínimo — grupo de controle que isola o custo da API sem o *overhead* da biblioteca. |
| **WebGPU-RAW** | WebGPU puro, equivalente direto do anterior. |

Comparar RAW e Three.js permite atribuir uma diferença de desempenho à API em si ou à implementação do `WebGPURenderer`. Os modos RAW não fazem *frustum culling*, então a comparação de tempo de quadro é sempre feita **dentro** de cada grupo, nunca entre Three.js e RAW.

### Dois eixos experimentais independentes

- **Progressão de carga de textura (Cenários A–D):** mesma geometria-base (Amazon Lumberyard Bistro, cena *Exterior*), variando só a resolução de textura: sem textura, 512, 1024 e 2048 px. O cenário D é um teste de ruptura, fora do escopo original.
- **Estresse de *Draw Calls* (N = 500 / 2000 / 5000):** textura fixa, variando o número de objetos. São cópias independentes (`scene.clone()`, sem `THREE.InstancedMesh`, decisão deliberada para não colapsar os *draw calls* que o eixo quer medir) de um objeto extraído do próprio modelo (a Vespa do Bistro), com 3 *draw calls* por cópia nos modos RAW.

### Controle experimental

- **Stack simples:** *Vanilla JavaScript* + Vite, sem *frameworks* reativos.
- **Hardware fixo:** notebook Acer Nitro AN517-54, Intel Core i7-11800H, 16 GB de RAM, GPU NVIDIA GeForce RTX 3050 Laptop (4 GB de VRAM), Windows 11, na tomada.
- **Navegador:** **Microsoft Edge 156**, com sincronização vertical (vsync) e limite de quadros desativados (`--disable-frame-rate-limit --disable-gpu-vsync`), para medir a capacidade da *pipeline* e não o teto do monitor. O Chrome 156 foi descartado porque recusava criar parte dos blobs de textura do Cenário D (`ERR_BLOB_OUT_OF_MEMORY`) nesta máquina.
- **GPU dedicada:** os dois renderizadores usam `powerPreference: "high-performance"`, e o script invalida ensaios em que a GPU NVIDIA não esteja sob carga.
- **Câmera 100% automatizada:** nenhuma interação humana durante os 60 s de cada ensaio, com um trilho (*spline* Catmull-Rom) que garante a mesma posição da câmera no mesmo instante em todas as combinações.
- **Repetições e ordem:** 28 combinações (16 de textura + 12 de *draw calls*) × 9 repetições (3 lotes × 3 repetições) = **252 ensaios válidos de 60 s**. A ordem é sorteada de novo a cada repetição (blocos aleatorizados), com um ensaio de aquecimento descartado por lote, ventoinhas no máximo e registro de temperatura, *clock* e *throttling* para auditoria.
- **Integridade:** ensaios em que alguma textura não carregou, ou em que a GPU dedicada não estava sob carga, são invalidados e repostos.

---

## 📊 Métricas Coletadas

Métricas primárias: tempo de quadro médio, VRAM média e energia por quadro. As demais são exploratórias.

### Renderização

| Métrica | Como é medida |
|---|---|
| FPS | `1/Δt` por quadro |
| *Frame Time* (médio, máx.) | `performance.now()` por quadro |
| *Draw Calls* por quadro | `renderer.info` (Three.js) / contagem manual (RAW), ponderado pelo tempo de quadro |
| VRAM alocada (MB) | `nvidia-smi --query-gpu=memory.used`, processo externo ao navegador |
| *Time to First Frame* (TTFF) | Requisição de rede + descompressão Draco até o primeiro pixel |
| Tempo de GPU / *Overhead* de CPU | *Timestamp queries* nativas (`timestamp-query` no WebGPU, `EXT_disjoint_timer_query_webgl2` no WebGL2). O overhead de CPU é o tempo de quadro menos o tempo de GPU, e só é interpretável quando consistentemente positivo. |

### Green IT (Computação Verde)

| Métrica | Como é medida |
|---|---|
| Potência instantânea (W) | `nvidia-smi`, solicitado a 10 Hz. **O sensor da placa atualiza a cada cerca de 500 ms, então a resolução efetiva é de cerca de 2 Hz.** |
| Energia por quadro (J) | `Potência × Δt_quadro`. É a medida de eficiência energética usada nas comparações. |
| Frames por watt | FPS ÷ Watts |
| Consumo acumulado (J/Wh) | Integral trapezoidal da potência nos 60 s. Reportado só de forma descritiva, porque sem limite de quadros o trabalho entregue difere entre as APIs. |
| *Clock* e *throttling* | `clocks.current.graphics` + `clocks_throttle_reasons.*_thermal_slowdown` |

> **Atenção:** a potência é a da GPU dedicada inteira, incluindo o consumo em repouso. A energia da CPU **não** é medida, e o erro do sensor da GPU não foi validado para este equipamento. A energia é uma medida indicativa.

---

## 📈 Análise estatística

A unidade de análise é a média de cada ensaio de 60 s (N = 9 por combinação). As comparações são sempre WebGPU contra WebGL dentro do mesmo grupo (Three.js e RAW), para cada cenário e métrica.

- **Teste:** Brunner-Munzel, com valor-p exato por permutação (adequado a N pequeno, sem supor normalidade nem variâncias iguais).
- **Múltiplas comparações:** correção de Holm.
- **Tamanho do efeito:** diferença percentual entre as médias e efeito relativo A de Vargha-Delaney (0,5 = sem diferença).
- Ausência de significância não indica equivalência: com N = 9, o poder para diferenças pequenas é limitado.

---

## 🚀 Como Executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (LTS)
- **Microsoft Edge** instalado (usado nos dados oficiais). O Google Chrome também funciona para uso geral, mas não reproduz o Cenário D nesta configuração (limite de blobs). A coleta usa o navegador real do sistema, não o Chromium do Playwright, para respeitar a preferência de GPU dedicada do Windows.
- GPU NVIDIA dedicada, se quiser as métricas de energia e VRAM (`nvidia-smi` no PATH)
- Windows (a coleta automatizada usa PowerShell/WMI para auditar o sistema; a visualização manual roda em qualquer SO)

### Instalação

```bash
git clone https://github.com/VictorQuerinoMartins/webgpu-vs-webgl-benchmark.git
cd webgpu-vs-webgl-benchmark
npm install
```

### Rodar o visualizador (modo manual/debug)

```bash
npm run dev
```

Abre em `http://localhost:5173`. Parâmetros de URL: `?api=webgl|webgpu&cenario=a|b|c|d` (ou `?densidade=500|2000|5000` para o eixo de *draw calls*). O modo manual serve para *debug* visual — **não gera dado oficial**.

### Coletar dados oficiais

Com `npm run dev` rodando em outro terminal:

```bash
npm run coletar -- --canal msedge --modos webgl,webgpu,webgl-raw,webgpu-raw --cenarios a,b,c,d,n500,n2000,n5000 --repeticoes 3
```

Um lote com `--repeticoes 3` gera 3 repetições por combinação. Os dados do TCC vêm de **3 lotes** (9 repetições por combinação).

| Flag | Efeito |
|---|---|
| `--canal` | Navegador a usar (`msedge`, `chrome`) |
| `--modos` / `--cenarios` / `--repeticoes` | Quais combinações rodar e quantas vezes |
| `--intervalo-blocos <min>` | Pausa entre rodadas, para recuperação térmica |
| `--sem-randomizar` | Desativa a randomização em blocos |
| `--sem-metricas-gpu` | Desativa potência/VRAM/clock (máquinas sem GPU NVIDIA) |
| `--sem-aquecimento` | Pula o ensaio de aquecimento descartado |

---

## 🛠️ Scripts do Projeto

| Script | Função |
|---|---|
| `scripts/automatizar_coleta.mjs` (`npm run coletar`) | Orquestra a coleta oficial via Playwright |
| `scripts/analisar_energia.mjs` (`npm run analisar-energia`) | Correlaciona o relatório de um ensaio com o log de potência (energia, VRAM, temperatura, *clock*) |
| `scripts/consolidar_medias.mjs` | Agrega as repetições de `resultados/` em CSV por combinação |
| `scripts/analise_estatistica.mjs` | Comparações estatísticas WebGPU × WebGL |
| `scripts/gerar_tabela_txt.mjs` | Gera tabelas de texto a partir do CSV consolidado |
| `scripts/gerar_graficos.py` | Gera as figuras (tempo de quadro, VRAM, frames por watt etc.) |
| `scripts/extrair_objeto.mjs` | Extrai e poda um objeto de um GLB (usado para gerar `vespa.glb`) |
| `scripts/spotcheck_vram_processo.mjs` | Verificação pontual de VRAM por processo |

---

## 📁 Estrutura de Resultados

```
resultados/
├── threejs-webgl/, threejs-webgpu/, raw-webgl/, raw-webgpu/   # relatórios brutos por modo, em ensaioN/
├── power_logs/                                                 # logs do nvidia-smi (potência/VRAM/temperatura/clock)
├── spotcheck_vram/                                             # verificação pontual de VRAM (fora do dataset oficial)
└── conclusões/
    ├── *.md                                                    # análises em texto
    └── dados-gerados/                                          # CSV, tabelas e comparações, recriados por script
```

---

## ⚠️ Limitações

- Um único equipamento (RTX 3050 Laptop, 4 GB), um navegador (Edge 156) e a condição **sem vsync**. Os resultados não devem ser generalizados além disso.
- As cópias do eixo de *draw calls* compartilham geometria e material, o que reduz o custo de troca de estado do WebGL. O empate dos modos RAW vale para essa condição.
- Os modos RAW não fazem *frustum culling*; compare WebGL com WebGPU dentro de cada grupo.
- N = 9 por combinação, com repetições apenas aproximadamente independentes (mesma máquina, três lotes). A deriva térmica foi mitigada, não eliminada.
- Energia: só a GPU, com sensor de resolução efetiva de cerca de 2 Hz. O mecanismo do ganho do WebGPU no Three.js **não foi estabelecido**; é uma hipótese.

---

## 📚 Documentação Adicional

- [`RULES.md`](RULES.md) — requisitos para rodar e o que não alterar sem cuidado.
- [`apresentacao/Defesa_TCC_WebGL_WebGPU.pdf`](apresentacao/Defesa_TCC_WebGL_WebGPU.pdf) — slides da defesa do TCC.

---

## 🧱 Stack Tecnológica

- **Vite** — *bundler* e servidor de desenvolvimento
- **Three.js `0.185.1`** — `WebGLRenderer` e `WebGPURenderer`, versão travada para reprodutibilidade
- **WebGL2** / **WebGPU** puros — nos dois modos RAW
- **Playwright** (`playwright-core`) — automação da coleta
- **@gltf-transform** — preparação e compressão Draco dos modelos `.glb`

---

## 🤖 Uso de IA

Um modelo de linguagem (Claude, da Anthropic) foi usado como apoio na elaboração de partes do código da bancada e na revisão do texto. A definição da metodologia, a coleta dos dados, a análise e as conclusões são de responsabilidade do autor.

---

## 📖 Como citar

MARTINS, Victor Querino. **WebGL e WebGPU em Renderização Arquitetônica de Larga Escala: Um Estudo Comparativo de Desempenho e Eficiência Energética.** Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação) — Universidade Estadual do Paraná, Campus Apucarana, 2026.

## 📄 Licença

Código sob a licença [MIT](LICENSE). O modelo Amazon Lumberyard Bistro pertence à Amazon/NVIDIA e segue os termos da sua distribuição original (ORCA).
