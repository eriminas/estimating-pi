# estimating-pi
 
Notebooks para estimar π com Monte Carlo clássico, números aleatórios quânticos e estimação quântica de amplitude (QAE), incluindo execuções em hardware quântico da IBM.
 
Este repositório é o material suplementar de um artigo submetido à *Revista Brasileira de Ensino de Física* (RBEF). A estimativa de π é usada para investigar se métodos quânticos oferecem vantagem sobre os clássicos, e em que condições. Cada experimento compara os métodos segundo um critério diferente:
 
| Critério | Resultado |
|---|---|
| Mesma resolução geométrica (14 bits por coordenada) | As estimativas clássica e quântica são estatisticamente indistinguíveis; ambas convergem para o valor do grid, e não para π |
| Mesmo orçamento de bits aleatórios | Existe uma resolução ótima, e ela não depende da origem dos bits |
| Mesmo número de consultas ao oráculo (simulação ideal) | O erro da QAE decai com expoente próximo de −1 no número de consultas, contra −1/2 do Monte Carlo, mas a QAE não corrige o viés de discretização |
| Hardware real (`ibm_fez`, 156 qubits) | Desbalanceamento dos qubits sem efeito mensurável em π; o sinal da QAE se aproxima do ruído a partir de 98 portas de dois qubits |
 
Os notebooks estão organizados como guias de laboratório para professores e estudantes. A fundamentação teórica, as equações e a discussão completa estão no artigo.
 
## Notebooks
 
| Notebook | Conteúdo | Tempo de execução |
|---|---|---|
| `Exper1_MesmaResolucao.ipynb` | Experimento 1: gerador pseudoaleatório × circuito quântico ideal com a mesma resolução; viés de discretização; sensibilidade ao desbalanceamento dos bits | cerca de 1 min |
| `Exper2_MesmaEntropia.ipynb` | Experimento 2: orçamento fixo de bits aleatórios; viés, variância e erro quadrático médio; resolução ótima | 1 a 2 min |
| `Exper3_QAE_OraculoCirculo.ipynb` | Experimento 3: oráculo do círculo, rotação de Grover, quatro variantes de QAE × Monte Carlo, efeito do ruído | cerca de 25 min (cerca de 6 min com `R = 5`) |
| `Exper4_Hardware_IBM.ipynb` | Experimento 4: números aleatórios quânticos e QAE em um processador IBM; ensaio local, hardware real ou reanálise dos dados gravados | 2 a 5 min no ensaio; cerca de 1 min de QPU no hardware |
| `Exper5_Figuras_Ruido_Hardware.ipynb` | Gera as figuras de ruído e de hardware do artigo (600 dpi) a partir dos dados gravados | menos de 1 min |
 
Todos os notebooks seguem a mesma estrutura:
 
1. **Pense antes de executar:** perguntas norteadoras e previsões, a responder antes de executar qualquer célula.
2. **Implementação:** código comentado, com a explicação de cada passo e dos parâmetros editáveis.
3. **Análise dos resultados:** gráficos e tabelas com perguntas de leitura; a interpretação fica recolhida até ser aberta.
4. **Desafio:** exercícios e propostas de investigação.
5. **Notas para o professor:** respostas esperadas. Esta seção pode ser removida antes de entregar o notebook aos estudantes.
 
Todos os notebooks guardam as saídas da execução de referência, de modo que podem ser estudados sem ser executados.
 
## Arquivos de dados
 
Os arquivos de resultados gravados pelos notebooks estão incluídos. Assim, todas as figuras e tabelas do artigo podem ser reproduzidas sem refazer os experimentos nem usar hardware quântico.
 
| Arquivo | Gerado por | Conteúdo |
|---|---|---|
| `exp1_resumo.csv`, `exp1_runs.csv`, `exp1_vies_vs_bits.csv`, `exp1_sensibilidade_delta.csv` | Notebook 1 | Estatísticas-resumo, as 1000 estimativas de cada modelo, viés em função dos bits, sensibilidade ao desbalanceamento |
| `exp2_mse_vs_bits.csv` | Notebook 2 | Viés, desvio-padrão e RMSE em função dos bits por coordenada |
| `exp3_qae_varredura.csv`, `exp3_recursos_portas.csv`, `exp3_ruido_fakefez.csv` | Notebook 3 | Varredura QAE × Monte Carlo, contagem de portas de dois qubits, estimativas com o modelo de ruído do `FakeFez` |
| `exp4_hardware_dados_hardware.npz` | Notebook 4 (hardware) | Bits brutos e contagens da QAE no `ibm_fez` (100 000 shots × 140 qubits; 10 000 shots por profundidade de Grover), com os IDs dos jobs |
| `exp4_qrng_por_qubit_hardware.csv`, `exp4_pi_hardware_hardware.csv`, `exp4_qae_hardware_hardware.csv` | Notebook 4 (hardware) | Desbalanceamento por qubit, π com bits do hardware, estimativas da QAE |
| `exp4_hardware_dados_ensaio.npz` e os três arquivos `*_ensaio.csv` | Notebook 4 (ensaio local) | As mesmas análises no processador simulado `FakeFez` |
 
O notebook 4 grava seus arquivos sem os finais `_hardware` e `_ensaio`. Esses finais foram acrescentados depois, para guardar os resultados dos dois modos. Se você executar o notebook 4, renomeie os arquivos gerados antes de usá-los no notebook 5.
 
## Como executar
 
### Google Colab (recomendado)
 
Abra um notebook diretamente deste repositório:
 
```
https://colab.research.google.com/github/eriminas/estimating-pi/blob/main/<notebook>.ipynb
```
 
Os notebooks 1 a 4 começam com um passo que instala as bibliotecas necessárias; execute-o e depois execute as células em ordem. O notebook 5 pede o envio dos arquivos de dados que estiverem faltando na pasta de trabalho.
 
### Localmente
 
Clone o repositório e mantenha os notebooks e os arquivos de dados na mesma pasta:
 
```bash
git clone https://github.com/eriminas/estimating-pi.git
cd estimating-pi
pip install numpy scipy pandas matplotlib qiskit qiskit-aer qiskit-algorithms qiskit-ibm-runtime
jupyter lab
```
 
### Hardware quântico da IBM
 
O notebook 4 tem três modos, escolhidos no seu primeiro passo:
 
| Modo | Configuração | Custo |
|---|---|---|
| Ensaio local (padrão) | `USE_REAL_HARDWARE = False` | Sem conta e sem tempo de QPU |
| Hardware real | `USE_REAL_HARDWARE = True` e um token da IBM Quantum | Cerca de 1 min de QPU |
| Reanálise dos dados gravados | `USE_REAL_HARDWARE = False`, `OUT_FILE = "exp4_hardware_dados_hardware.npz"` e sem executar o passo de execução | Sem tempo de QPU |
 
Para o modo de hardware real, guarde o token nos *Secrets* do Colab com o nome `IBM_QUANTUM_TOKEN` ou, fora do Colab, salve-o com `QiskitRuntimeService.save_account(...)`. Nunca escreva o token em um notebook.
 
## Reprodutibilidade
 
As sementes aleatórias são fixas (`SEED = 2026`). Reexecutar os notebooks 1 a 3 deve reproduzir as saídas gravadas, salvo pequenas diferenças entre versões das bibliotecas. Resultados de hardware dependem da calibração do processador e variam de uma execução para outra.
 
## Como citar
 
Se usar este material, cite o artigo:
 
```
[Autores]. Estimativa de π com métodos clássicos e quânticos: uma investigação sobre
vantagem quântica organizada como sequência didática baseada em problemas.
Revista Brasileira de Ensino de Física (submetido).
```
 
## Licença
 
Distribuído sob a licença MIT. Veja o arquivo `LICENSE`.
 
