# Manual de Uso — GeoPlate 6489

Guia rápido ilustrado para operar o **GeoPlate 6489** (Simulador 3D e Interpretador Normativo de Prova de Carga em Placa — ABNT NBR 6489:2019).

---

## 1. Tela Principal — Placa, Prensa 3D e Bulbo de Boussinesq

![Tela principal 3D com corte transversal e bulbo de Boussinesq](./01_simulador_3d_bulbo.png)

*Print 1 — Vista 3D em corte transversal pelo eixo da placa com isóbaras de Boussinesq ativas.*

### Como operar a aba **Placa & Prensa**
1. **Aplicação de carga:** clique em **+ Estágio (+Δσ)** para avançar estágio por estágio, **Auto / Pausar** para rodar em tempo acelerado ou **Rodar Completo** para executar todo o carregamento e descarregamento normativo de uma vez.
2. **Protocolo NBR 6489:2019:** alterne entre **Lento (Item 4.4.1 — estabilização ≤ 5% entre 30 e 120 min)** e **Rápido (Item 4.4.2 — 10 min fixos por estágio)**.
3. **Geometria e cava:** selecione o diâmetro da placa (`0,80 m` padrão, `0,48 m` ou `0,30 m` mínimo) e a condição da cava (`Cava Aberta q = 0`, `Poço / Parcial` ou `Embutida q = σ'v0`).
4. **Visualização 3D:** use **Bulbo Boussinesq** e **Corte 3D** para inspecionar a distribuição de tensões e as camadas estratigráficas sob a placa; no celular sem suporte WebGL, o simulador alterna automaticamente para o **corte geológico 2D interativo**.
5. **Barra inferior:** acompanhe em tempo real $\sigma$ (kPa), $\rho$ (mm), $k_v$ (MN/m³) e o estágio ativo.

---

## 2. Sondagem SPT e Modo Campo Real (Interpretação Determinística)

![Modo Campo Real com curva medida interpretada via Van der Veen e NBR 6489](./02_modo_campo_real.png)

*Print 2 — Aba SPT & Campo com o caso publicado CEGEF-UFC (Almeida 2018) interpretado automaticamente.*

### Como usar o **Modo Campo Real** (laudo auxiliar sobre prova de carga medida)
1. Abra a aba **SPT & Campo** e role até o bloco azul **Modo Campo Real · Interpretar Curva Medida**.
2. **Entrada de dados:**
   - Para testar imediatamente, escolha um dos 4 casos brasileiros publicados em **Caso Real Publicado (1 Clique)** (Almeida 2018, Medeiros 2013, Riske 2015 ou Aguiar 2018); ou
   - Clique em **Baixar CSV Modelo** para ver o formato esperado, ou cole diretamente seus pares `tensão (kPa), recalque (mm)` (1 par por linha).
3. Selecione o **Solo p/ ks30 (Terzaghi)** (`Areia / Pedregulho` ou `Argila / Silte`) e o **Diâmetro da Placa** na aba 1.
4. Clique em **Interpretar Campo**. O painel calcula de forma determinística:
   - **$\sigma_{\text{rup}}$ governante** (menor valor entre $25\text{ mm}$, $D/30$ e ajuste de Van der Veen com $R^2$ na escala física);
   - **$\sigma_{\text{adm}}$ de campo ($\text{FS} = 2{,}0$, NBR 6122:2022)**, limitada ao critério de serviço $\rho = 10\text{ mm}$;
   - **$k_v$, $k_{s30}$ e $E_s$ retroanalisado** pela solução exata de placa rígida circular de Boussinesq.

### Como editar o perfil SPT (Simulador Paramétrico)
- Escolha um dos 3 perfis base anonimizados (`SP-01`, `SP-02` ou `SP-03`), ajuste a cota da placa $D_f$, o nível d'água `NA`, a condição **Natural (c/ Sucção)** vs. **Inundado (Sucção = 0)** ou edite qualquer metro de $N_{\text{SPT}}$ diretamente na tabela.

---

## 3. Relatório NBR 6489, Gráficos e Teste Round-Trip

![Relatório técnico NBR 6489 com curva carga-recalque, estabilização e alertas de validade](./03_relatorio_nbr6489.png)

*Print 3 — Aba Relatório NBR após ensaio completo, exibindo gráficos normativos, faixa de recalque e alertas.*

### O que conferir na aba **Relatório NBR**
1. **Mecanismo governante e faixa de recalque:** o quadro superior indica se o solo rompeu por **Ruptura Geral**, **Ruptura Local/Compressível ($I_r < I_{r,\text{cr}}$)** ou **Puncionamento em Camada Mole**, além da faixa de incerteza de recalque em $\sigma_{\text{adm}}$ (otimista – central – conservador + verificação de Schmertmann 1978).
2. **Alertas de Validade:** quadro âmbar automático que sinaliza efeitos de escala, risco de colapso em solos fofos ($N \le 5$) e a dispersão física típica do modo SPT.
3. **Gráficos normativos:** curva **Tensão $\sigma$ × Recalque $\rho$** (com ciclo de descarga em azul e linhas de referência de `10 mm` e `25 mm`) e curva de **estabilização temporal** por estágio.
4. **Memória de Cálculo:** clique em **▸ Memória de Cálculo · Equações & Normas Aplicadas** para consultar as formulações exatas do motor.
5. **Exportação e Round-Trip:**
   - **Enviar Curva p/ Modo Campo (Round-Trip):** transfere o ramo de carregamento simulado diretamente para o interpretador de Campo Real para checagem de consistência numérica.
   - **Exportar CSV** e **Imprimir Laudo:** gera planilha CSV compatível com Excel ou impressão limpa em PDF.

---

## Como capturar os 3 prints antes de subir no GitHub (1 minuto)

Abra o arquivo `index.html` no seu navegador desktop (tela ~`1280×780`) e salve 3 capturas dentro da pasta `docs/` com estes nomes exatos:

1. **`docs/01_simulador_3d_bulbo.png`** → Clique 5 ou 6 vezes em **+ Estágio (+Δσ)** na aba *Placa & Prensa* até o bulbo de tensões ficar bem destacado sob a placa.
2. **`docs/02_modo_campo_real.png`** → Vá na aba *SPT & Campo*, selecione **CEGEF-UFC (Almeida 2018 · 30cm)** e capture o quadro azul do laudo interpretado.
3. **`docs/03_relatorio_nbr6489.png`** → Clique em **Rodar Completo** (o app abre automaticamente a aba *Relatório NBR* com os dois gráficos preenchidos) e capture a tela.

Assim que esses 3 arquivos estiverem em `docs/`, todas as imagens deste manual e do `README.md` aparecem automaticamente no GitHub.
