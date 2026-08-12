# Testes Unitários

Este repositório contém os exercícios de testes unitários utilizando ``unittest`` da disciplina **Automação de Testes de Software**.

## Estrutura do repositório

```
TESTES_UNITARIOS/
├─ assets/
│  └─ Exercício ATS02.pdf
├─ core/
│  ├─ __init__.py
│  ├─ ex1_verificador_idade.py
│  ├─ ex2_calculadora_desconto.py
│  ├─ ex3_cadastro_usuarios.py
│  └─ ex4_carrinho_compras.py
├─ tests/
│  ├─ __init__.py
│  ├─ test_ex1_verificador_idade.py
│  ├─ test_ex2_calculadora_desconto.py
│  ├─ test_ex3_cadastro_usuarios.py
│  └─ test_ex4_carrinho_compras.py
└─ README.md
```

### Código

- `core/ex1_verificador_idade.py` — função `pode_dirigir(idade)`.
- `core/ex2_calculadora_desconto.py` — função `calcular_desconto(valor, percentual)`.
- `core/ex3_cadastro_usuarios.py` — função `cadastrar_senha(senha)`.
- `core/ex4_carrinho_compras.py` — classe `CarrinhoDeCompras`.

### Testes

- `tests/test_ex1_verificador_idade.py`
- `tests/test_ex2_calculadora_desconto.py`
- `tests/test_ex3_cadastro_usuarios.py`
- `tests/test_ex4_carrinho_compras.py`

## Como executar os testes

- Rodar toda a suíte (recomendado):

```powershell
python -m unittest discover -v
```

- Rodar um módulo de teste específico (recomendado em vez de executar o arquivo diretamente):

```powershell
python -m unittest tests.test_ex1_verificador_idade -v
```

- Executar um arquivo de teste diretamente (não recomendado) — ajuste `PYTHONPATH` primeiro:

```powershell
$env:PYTHONPATH = '.'
python .\tests\test_ex1_verificador_idade.py
```

## Autor

**Felipe Viana**