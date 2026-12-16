# Dados do curso

Arquivos de dados usados nas aulas. Nos notebooks, eles são lidos direto deste repositório, por exemplo:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/curso-ia-do-zero/curso/main/dados/exames.csv")
```

| Arquivo | Conteúdo | Origem | Licença |
|---|---|---|---|
| `exames.csv` | 1.000 pacientes fictícios com idade, glicemia, hemoglobina, leucócitos e diagnóstico (saudável, diabetes, anemia ou infecção) | Sintético, gerado por código na Aula 5.9. Não representa pessoas reais nem serve para uso médico. | CC BY 4.0 |
| `imoveis.csv` | Imóveis fictícios com bairro, área, quartos e preço | Sintético, gerado por código na Aula 5.4 | CC BY 4.0 |

Novos conjuntos de dados reais entram aqui sempre com a fonte original e a licença.
