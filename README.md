# Segurança de Informação: material complementar

Material do livro **Segurança de Informação: Fundamentos, criptografia, gestão de riscos e LGPD**, de Sérgio Francisco Tavares de Oliveira Mendonça (Edição do autor, Garanhuns, 2027).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25464414.svg)](https://doi.org/10.5281/zenodo.25464414)

## Conteúdo

| Pasta ou arquivo | O que há |
| --- | --- |
| [`slides/`](slides/) | slides das Aulas 01 a 23 e dois estudos dirigidos, em PDF, por capítulo |
| [`notebooks/`](notebooks/) | notebooks dos Capítulos 1 e 2 do livro |
| [`atividades/`](atividades/) | captura de tráfego sintética usada na atividade da Aula 17 |
| `requirements.txt` | bibliotecas usadas |
| [`LEIAME.txt`](LEIAME.txt) | instruções de uso |

## Notebooks no Google Colab

| Capítulo | Tema | Abrir |
| --- | --- | --- |
| 1 | Fundamentos e pilares | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sftom/seguranca-de-informacao/blob/main/notebooks/cap-01-fundamentos-pilares.ipynb) |
| 2 | Criptografia moderna | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sftom/seguranca-de-informacao/blob/main/notebooks/cap-02-criptografia-moderna.ipynb) |

## No próprio computador

É preciso o Python 3.11 ou mais recente.

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1      # Linux e macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

A instalação das demais ferramentas está no Apêndice B do livro. Use-as apenas em ambiente próprio ou autorizado.

## Licença

© 2027 Sérgio Francisco Tavares de Oliveira Mendonça. Material sob [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br). A licença não se aplica ao texto do livro nem a conteúdo de terceiros citado nos materiais.
