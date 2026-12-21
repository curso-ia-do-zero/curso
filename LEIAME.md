# Dados do curso

Arquivos de dados usados nas aulas. Nos notebooks, eles são lidos direto deste repositório, por exemplo:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/curso-ia-do-zero/curso/main/plantas.csv")
```

| Arquivo | Conteúdo | Origem | Licença |
|---|---|---|---|
| `plantas.csv` | 1.000 plantas fictícias com idade em dias, umidade do solo, índice de verde da folha, manchas por folha e diagnóstico (saudável, falta de água, falta de nutriente ou praga) | Sintético, gerado por código na Aula 5.9. Não representa nenhuma horta real. | CC BY 4.0 |
| `imoveis.csv` | Imóveis fictícios com bairro, área, quartos e preço | Sintético, gerado por código na Aula 5.4 | CC BY 4.0 |
| `pinguins_bruto.csv` | 344 pinguins reais (espécies Adélia, Antártico e Gentoo) medidos na Antártida entre 2007 e 2009, na versão bruta, usada na Aula 5.10 | **Real.** Coletado por Kristen Gorman e pela estação Palmer LTER; cópia sem alterações do arquivo `penguins_raw.csv` do pacote [palmerpenguins](https://allisonhorst.github.io/palmerpenguins/) (Horst, Hill e Gorman, 2020, doi:10.5281/zenodo.3960218). Artigo original: Gorman, Williams e Fraser (2014), doi:10.1371/journal.pone.0090081 | CC0 (domínio público) |

Novos conjuntos de dados reais entram aqui sempre com a fonte original e a licença.
