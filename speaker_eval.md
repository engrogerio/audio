# 📘 Guia Técnico – Especificações de Caixas de Som Passivas

Este documento consolida as principais informações sobre **especificações de áudio em caixas de som passivas**, suas metodologias de cálculo e como realizar medições práticas.

---

## 🔊 Principais Especificações de uma Caixa Passiva

1. **Potência nominal (RMS)**  
   Potência contínua que a caixa suporta sem distorção ou dano.

2. **Potência de pico**  
   Valor máximo suportado em curtos instantes (geralmente marketing).

3. **Impedância**  
   Resistência elétrica à passagem da corrente alternada do sinal de áudio (normalmente 4Ω, 6Ω ou 8Ω).

4. **Sensibilidade**  
   Eficiência em transformar energia elétrica em acústica, medida em dB/W/m.

5. **Resposta de frequência**  
   Faixa de frequências reproduzida pela caixa.

6. **Frequência de crossover**  
   Ponto em que o divisor interno separa graves, médios e agudos.

7. **SPL Máximo (Sound Pressure Level)**  
   Volume máximo sem distorção.

8. **Dispersão (cobertura)**  
   Abertura horizontal e vertical do som em graus.

---

## 📐 Metodologia de Cálculo e Medição

| **Especificação**        | **Como é medida**                                                                 | **Fórmula / Norma**                                                                 |
|---------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **1. Potência RMS**       | Aplica-se sinal contínuo (ruído rosa/seno) até o limite térmico/linear do falante | \( P_{RMS} = \dfrac{V_{RMS}^2}{R} \) — IEC 60268-5 |
| **2. Potência de Pico**   | Sinal de curta duração até o limite físico/mecânico                               | Normalmente 2× a 4× RMS (não normatizado)                                           |
| **3. Impedância**         | Mede-se tensão e corrente em várias frequências                                   | \( Z(f) = \dfrac{V(f)}{I(f)} \) — valor nominal (4Ω, 8Ω)                            |
| **4. Sensibilidade**      | 1W aplicado, microfone a 1m mede o nível de pressão sonora                        | \( SPL = 20 \cdot \log_{10} \dfrac{p}{p_0} \), com \(p_0 = 20 \mu Pa\)              |
| **5. Resposta de Freq.**  | Varredura senoidal ou ruído rosa; mede SPL vs Hz                                  | Faixa típica: “45 Hz – 20 kHz ±3 dB”                                                |
| **6. Crossover**          | Determinado pelo divisor passivo (filtros RC/LC)                                  | \( f_c = \dfrac{1}{2 \pi RC} \) (1ª ordem); ponto –3 dB                             |
| **7. SPL Máx.**           | Calculado a partir da sensibilidade + potência RMS                                | \( SPL_{max} = Sensibilidade + 10 \cdot \log_{10}(P_{RMS}) \)                       |
| **8. Dispersão**          | Mede-se SPL em vários ângulos; ângulo a –6 dB define cobertura                    | Ex.: 90° (H) × 60° (V) — medição em campo anecoico                                  |

---

## 🎚️ Medição da Sensibilidade

### Como injetar 1W no teste
1. **Calcular a tensão necessária**:
   - Caixa 8Ω → \( V_{RMS} = 2,83 V \)  
   - Caixa 4Ω → \( V_{RMS} = 2,0 V \)

2. **Gerar o sinal de teste**:
   - Senóide em **1 kHz** (referência típica)  
   - Ou **ruído rosa normalizado** (mais realista)  

3. **Medição acústica**:
   - Microfone a **1 metro** da caixa, no eixo frontal.  
   - Ambientes: câmara anecoica ou espaço aberto afastado de paredes/reflexões.  
   - Valor obtido = **sensibilidade em dB SPL**.

---

## 🔧 Setup Caseiro Aproximado

### Equipamentos necessários
- Gerador de sinal (software ou app)  
- Amplificador para a caixa passiva  
- Multímetro True-RMS  
- Microfone de medição calibrado (ex.: UMIK-1)  
- Notebook com software (REW – Room EQ Wizard)

### Passo a passo
1. Posicione a caixa em espaço aberto, afastada de reflexões.  
2. Gere sinal de 1 kHz no amplificador.  
3. Ajuste o volume até medir 2,83 V RMS (8Ω) ou 2,0 V RMS (4Ω) nos terminais.  
4. Coloque o microfone a 1 metro, alinhado com o centro do falante.  
5. Leia o SPL no software → este é o valor da sensibilidade.  

### Exemplo prático
- Caixa 8 Ω, tensão aplicada: 2,83 V RMS  
- Sinal: senóide 1 kHz  
- Medição a 1 m: **91,5 dB SPL**  

Resultado:  
**Sensibilidade ≈ 91,5 dB (1W/1m)**  

---

## 📌 Conclusão
- A sensibilidade é a métrica mais crítica para entender o **quanto de pressão sonora** uma caixa produz com pouca potência.  
- Mesmo sem laboratório, é possível fazer medições aproximadas com **multímetro, microfone e software de análise**.  
- Para aplicações profissionais, recomenda-se seguir normas **IEC 60268-5** e **AES2-2012** em ambiente controlado.

---
