# GeoPlate 6489

**Simulador 3D Interativo e Interpretador Normativo de Prova de Carga em Placa (ABNT NBR 6489:2019)**

![GeoPlate 6489 — Corte 3D e Bulbo de Boussinesq](docs/01_simulador_3d_bulbo.png)

> **Guia ilustrado passo a passo:** consulte o [Manual de Uso com Prints](docs/MANUAL_DE_USO.md).

`GeoPlate 6489` é uma ferramenta open-source, zero-instalação (roda 100% no navegador desktop e celular), construída com arquitetura modular limpa (`domain → physics → renderer/ui → app`) e protegida por um **Harness Gate determinístico de 6 estágios** (incluindo *Property-Based Testing* com 1.020 invariantes físicos e *Mutation Testing* com `23/23` mutantes mortos).


## Interface e Modo Campo Real

![GeoPlate 6489 v9.6: Simulador 3D de Prova de Carga em Placa](docs/assets/geoplate_3d_simulador.png)

*Vista 3D interativa com placa rigida, bulbo de Boussinesq em corte e controle de estagios conforme ABNT NBR 6489:2019.*

![GeoPlate 6489 v9.6: Modo Campo Real e Curva Carga x Recalque](docs/assets/geoplate_curva_campo.png)

*Modo Campo Real: interpretacao de curvas carga x recalque (Van der Veen / NBR 6122) com ensaio real carregado.*

## O que a ferramenta faz (Modo Duplo)

1. **Modo Campo Real (Semiprofissional · Determinístico):**
   - Recebe pares reais medidos em campo ($\sigma$ em kPa × $\rho$ em mm) via colagem, CSV ou casos clássicos brasileiros em 1 clique (Almeida 2018, Medeiros 2013, Riske 2015, Aguiar 2018).
   - Calcula automaticamente o ajuste de **Van der Veen (1953)** com $R^2$ na escala física, critérios de ruptura convencional ($\rho = 25\text{ mm}$ e $D/30$), tensão de serviço ($\rho = 10\text{ mm}$), **tensão admissível de campo ($\text{FS} = 2{,}0$, NBR 6122:2022)**, coeficiente de reação vertical $k_v$, $k_{s30}$ de Terzaghi (areia vs. argila) e **retroanálise exata de $E_s$** via placa rígida de Boussinesq.
2. **Modo Simulador Paramétrico 3D (Didático & Pré-dimensionamento):**
   - Simula em tempo acelerado os protocolos **Lento (SML — Item 4.4.1)** e **Rápido (QML — Item 4.4.2)** da **ABNT NBR 6489:2019**, com estabilização física governada por adensamento de Terzaghi (1943).
   - Renderiza em **WebGL PBR 3D** (com corte transversal automático e bulbo de isóbaras de Boussinesq) e faz *fallback* automático para **corte geológico 2D interativo** em dispositivos móveis sem suporte WebGL.
   - Permite enviar a curva simulada diretamente para o Modo Campo Real (*round-trip*) e baixar o CSV completo.

## Escopo e Limites de Uso

- **Modo Campo Real:** determinístico e aderente às fórmulas analíticas clássicas (erro `0,00%–0,03%` vs. cálculo manual). Adequado como ferramenta auxiliar de interpretação técnica sob revisão e ART de profissional habilitado.
- **Modo Simulador SPT:** destinado a **ensino de engenharia geotécnica, planejamento de prova de carga e estudo paramétrico**. **Não substitui o ensaio físico de campo.** Em validação cega sobre 422 casos reais publicados na literatura, a previsão puramente a partir de $N_{\text{SPT}}$ apresentou erro absoluto mediano (`MedAE`) de `26,5%` em $q_{\text{ult}}$ e `49,0%` em recalque (refletindo a dispersão intrínseca do ensaio SPT), razão pela qual o relatório exibe explicitamente a faixa de incerteza (`settlementBandAtAdm_mm`) e alertas de validade.

## Rastreabilidade de Equações e Normas

| Módulo | Formulação / Norma | Aplicação e Limite de Validade |
| :--- | :--- | :--- |
| `nbr6489_protocol.js` | ABNT NBR 6489:2019 (4.4.1 SML / 4.4.2 QML) | Incrementos, marcos de leitura, critério de estabilização $\le 5\%$ e descarga |
| `nbr6489_protocol.js` | ABNT NBR 6122:2022 | $\text{FS} = 3{,}0$ (SPT teórico) e $\text{FS} = 2{,}0$ (prova de carga real) |
| `bearing_capacity.js` | Vesić (1973) + $I_r$ / $I_{r,\text{cr}}$ | Capacidade de carga circular/retangular com ruptura geral e local/compressível |
| `bearing_capacity.js` | Brown & Meyerhof (1969) / Meyerhof & Hanna (1978) | Puncionamento em camada mole subjacente + espraiamento 2:1 líquido com $B/L$ |
| `settlement_model.js` | Boussinesq + Steinbrenner/Bowles $I_w(L/B)$ | Integração estratificada exata com cauda até $\infty$ e verificação Schmertmann (1978) |
| `settlement_model.js` | Kondner (1963) + Terzaghi (1943) | Curva tensão-recalque hiperbólica ($R_f = 0{,}85$) e grau de adensamento $U(T_v)$ |
| `soils_catalog.js` | Teixeira (1996), Stroud (1974), Schmertmann (1978), Fredlund (1978) | Correlações SPT e sucção matricial não-linear acima do valor de entrada de ar ($10\text{ kPa}$) |
| `field_interpreter.js` | Van der Veen (1953) + Terzaghi (1955) | Extrapolação de ruptura unificada (0% divergência) e $k_{s30}$ para areia e argila |

## Como publicar no GitHub Pages em 2 minutos (sem montar site)

1. Crie um repositório público no GitHub (ex.: `geoplate-6489`).
2. Faça upload dos arquivos deste pacote na raiz do ramo `main` (o arquivo `index.html` já está pronto na raiz) e salve seus 3 prints dentro da pasta `docs/` seguindo o [Manual de Uso](docs/MANUAL_DE_USO.md).
3. Acesse **Settings → Pages → Build and deployment → Deploy from a branch**, selecione `main` e `/ (root)` e clique em **Save**.
4. Em cerca de 1 minuto o simulador estará no ar em `https://<seu-usuario>.github.io/geoplate-6489/`.

## Como rodar o Harness Gate e recompilar localmente

Requer **Node.js 18+** e **Python 3.10+** (zero dependências externas / sem `npm install`):

```bash
# Rodar os 6 estágios do Harness Gate (sintaxe, arquitetura, higiene, 20 testes, 1.020 invariantes e 23 mutantes)
node harness/run_gate.mjs

# Recompilar o bundle HTML standalone (só emite se os 6/6 estágios passarem)
python3 build.py --out-html index.html
```

## Licença

Distribuído sob licença [MIT](LICENSE).

## Aviso Tecnico e Licenca (MIT / As-Is)

Software distribuido sob licenca MIT, no estado em que se encontra (As-Is), para fins didaticos, de pesquisa e verificacao preliminar. A interpretacao geotecnica e o dimensionamento de fundacoes exigem ensaios de campo (ABNT NBR 6489:2019 e ABNT NBR 6484:2020), projeto conforme ABNT NBR 6122:2019 (Em1:2022) e responsabilidade tecnica com ART (Lei 6.496/77).
