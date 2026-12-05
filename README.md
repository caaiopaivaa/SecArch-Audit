# SecArch-Audit: Auditoria Visual Automatizada de Arquiteturas de Segurança de Redes

Projeto final desenvolvido para a disciplina **Visão Computacional (PPGTI3007 — 2026.2)** do Programa de Pós-Graduação em Tecnologia da Informação (PPGTI) do **IMD/UFRN** (Categoria 9: *LLMs e VLMs*).

O **SecArch-Audit** é um pipeline neuro-simbólico projetado para auditar arquiteturas de segurança de redes a partir de diagramas estáticos (PNG). Em vez de delegar o diagnóstico de conformidade diretamente a um *Vision-Language Model* (abordagem sujeita a alucinações em caminhos multi-salto), o sistema separa a percepção visual da verificação lógica formal.

---

## Como o Projeto Funciona

O sistema opera em dois estágios desacoplados:

1. **Extração Visual para Grafo (`Qwen2.5-VL-7B-Instruct` + QLoRA):**
   * O modelo base de 7B parâmetros é carregado em **4-bit (NF4)** e ajustado com adaptadores **LoRA ($r=16, \alpha=32$)** apenas nas camadas lineares do *decoder* de linguagem. O *encoder* visual permanece congelado para evitar *overfitting* ao estilo sintético e preservar generalização fora da distribuição (OOD).
   * O *fine-tuning* usa mascaramento exato de *loss* (calculada somente nos tokens da resposta) e alvo em **JSON compacto**, convertendo o diagrama em uma estrutura contendo `zones` (níveis de confiança $T_0$ a $T_3$), `assets` (vocabulário fechado de 13 *roles*) e `flows` (conexões dirigidas com protocolo).
2. **Auditoria Determinística em Grafos (`src/auditor.py` + `NetworkX`):**
   * O JSON extraído passa por um *parser* defensivo e é convertido em um grafo dirigido (`nx.DiGraph`).
   * O motor verifica formalmente (via `nx.all_simple_paths` e análise de atributos de zona) **4 políticas ortogonais de segurança**, além de mapear controles sem alta disponibilidade (SPOFs via `nx.articulation_points`):
     * **`MISSING_WAF`** (OWASP / NIST SP 800-41): tráfego de `external_user` atinge `web_server` sem passar por `waf`.
     * **`BYPASS_INTERNAL_FW`** (CIS / Zero Trust): ativo externo ou da DMZ ($T_0/T_1$) alcança `database` sem atravessar `internal_firewall`.
     * **`ADMIN_NO_BASTION`** (CIS / PAM): fluxo de `admin_user` chega a ativos internos ($T \ge 2$) sem mediação de `bastion_host`.
     * **`BACKUP_NOT_ISOLATED`** (NIST SP 800-209): `backup_vault` alocado em zona com $T < 3$ ou co-locado com servidores web/aplicação.
   * Ao final, o auditor emite um relatório rastreável com severidade, norma de referência e o caminho exato violador no grafo.

---

## Datasets e Principais Resultados

* **Dataset Sintético (800 diagramas):** gerado proceduralmente em Python (`diagrams` + `Graphviz`) com *ground truth* exato — 400 conformes, 240 com 1 falha e 160 com 2 falhas simultâneas — dividido de forma estratificada em `train` (640, com *augmentation* leve em 50%), `val` (80) e `test_synth` (80).
* **Dataset Real / OOD (`test_real`, 20 diagramas):** criado no **draw.io** em 4 estilos visuais inéditos (*Corporate Swimlane*, *Tech Blueprint*, *Whiteboard Sketch* e *Cloud Cards*) e vocabulário corporativo não visto no treino (*FortiGate, Palo Alto, Cloudflare WAF, Oracle RAC, Dell PowerProtect, CyberArk*).

| Split | Abordagem | JSON OK | Exact Match | Micro-F1 | Node F1 | Zone Acc | Edge F1 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sintético** ($n=80$) | B2: End-to-End (sem grafo) | 100,0% | 1,25% | 0,3042 | — | — | — |
| **Sintético** ($n=80$) | B1: Zero-Shot + NetworkX | 77,5% | 45,00% | 0,3725 | 0,7590 | 0,7570 | 0,5855 |
| **Sintético** ($n=80$) | **Proposto: QLoRA + NetworkX** | **100,0%** | **96,25%** | **0,9725** | **1,0000** | **0,9990** | **0,9951** |
| **Real OOD** ($n=20$) | B2: End-to-End (sem grafo) | 100,0% | 5,00% | 0,3488 | — | — | — |
| **Real OOD** ($n=20$) | B1: Zero-Shot + NetworkX | 80,0% | 40,00% | 0,3846 | 0,7382 | 0,7750 | 0,5005 |
| **Real OOD** ($n=20$) | **Proposto: QLoRA + NetworkX** | **100,0%** | **65,00%** | **0,7143** | **0,9913** | **0,9923** | **0,9268** |

**Principais achados:** (1) o modo *End-to-End* (B2) colapsou por falsos positivos sistemáticos (Precisão $\approx 0,20$); (2) o ajuste QLoRA com *encoder* visual congelado preservou **>99%** de fidelidade em nós, *roles* e zonas no conjunto OOD (atingindo **100%** de Exact Match em *Corporate Swimlane* e **80%** em *Tech Blueprint*, com zero erros semânticos nos casos de falha); e (3) a análise forense identificou o **Paradoxo da Aresta Crítica** — 6 dos 10 erros totais decorreram da omissão de uma única seta longa de *bypass* ($T_1 \to T_3$) cruzando múltiplas zonas.

---

## Estrutura do Repositório / Google Drive

Todos os notebooks leem e gravam artefatos de forma persistente em `/content/drive/MyDrive/SecArch_Audit/`:

```text
SecArch_Audit/
├── src/
│   ├── auditor.py                  # Motor simbólico NetworkX e parser defensivo de JSON
│   ├── prompts.py                  # Prompts padronizados (extração de grafo e baseline E2E)
│   └── metrics.py                  # Métricas estruturais via alinhamento Húngaro
├── dataset/
│   ├── images/                     # 800 PNGs sintéticos (secarch_0000.png .. secarch_0799.png)
│   ├── real/                       # 20 PNGs OOD (real_01.png .. real_20.png) + templates .drawio
│   └── splits/                     # train.jsonl, val.jsonl, test_synth.jsonl, test_real.jsonl
├── models/
│   └── qwen25vl_secarch_qlora/     # Adaptador LoRA final (final_adapter/), checkpoints e histórico
├── results/
│   ├── baselines/                  # Predições B1 e B2 + summary_day3.json
│   ├── finetuned/                  # Predições QLoRA (sintético e OOD)
│   ├── evaluation/                 # summary_day5_ablation.json e day6_error_analysis.json
│   └── figures/                    # Gráficos de convergência, ablação e pranchas de erro
└── notebooks/                      # 01_SecArch_Gerador_Dataset.ipynb .. 07_SecArch_Demo_Interativa.ipynb
```


#### A. Testar o Sistema na Prática — Demonstração Interativa *(Recomendado | GPU T4 | ~3 min de carga)*

1. Abra `notebooks/07_SecArch_Demo_Interativa.ipynb` no Google Colab.
2. Ative a GPU em **Ambiente de execução → Alterar tipo de ambiente de execução → GPU T4** (ou L4/A100).
3. Execute as **Células 1, 2 e 3** para montar o Drive e carregar o `Qwen2.5-VL-7B` (4-bit) acoplado ao adaptador já treinado em `models/qwen25vl_secarch_qlora/final_adapter/`.
4. Execute a **Célula 4** para auditar casos OOD prontos (`real_01.png` e `real_17.png`) ou a **Célula 5** para fazer upload de qualquer diagrama PNG/JPG novo e visualizar o grafo reconstruído e o relatório explicável (~55 s por imagem na T4).


## Link para o projeto no Drive
### https://drive.google.com/drive/folders/1qqQQktPuiyr3RHRzLjyAjEGBPqZR3saD?usp=sharing
