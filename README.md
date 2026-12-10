# Simulador M1 — interface azul com equipamento em destaque

## Conteúdo
- `app_m1.py`: interface Streamlit com fluxograma de quatro blocos: corrente 5, M1, corrente 7 e corrente 6 como alimentação lateral. M1 aparece ampliado e destacado.
- `modelo_m1.py`: balanços e cálculo da acidificação.
- `quimica_carbonato.py`: equilíbrio químico do sistema carbonato.
- `requirements.txt`: dependências.

## Execução
```bash
pip install -r requirements.txt
streamlit run app_m1.py
```

## Informações exibidas no fluxograma
Cada corrente mostra espécies químicas, pH e vazão volumétrica. Na corrente 6, o pH é uma estimativa ideal calculada por `-log10(C_HCl)`, sob a hipótese de dissociação completa; não é uma previsão com coeficientes de atividade.

## Observações do modelo
A água é apresentada como solvente, mas não recebe concentração ou vazão molar calculada. HCl é considerado totalmente dissociado em H+ e Cl-. A recuperação de CO2 é um limite termodinâmico, não desempenho real de transferência de massa.
