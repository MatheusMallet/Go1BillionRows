# Go1BillionRows - Processamento de Medições Meteorológicas

Este projeto processa um grande volume de dados meteorológicos, calculando estatísticas como mínimo, máximo e média de temperatura por estação.

## Pré-requisitos
- Go instalado (https://golang.org/doc/install)
- Python 3 instalado (opcional, para geração de dados)

## Gerando dados de teste
Para gerar o arquivo `measurements.txt` com dados sintéticos:

```bash
python3 create.py 1000000
```
Substitua `1000000` pelo número desejado de registros.

## Executando o processamento em Go
Para rodar o código principal e processar o arquivo de medições:

```bash
go run main.go
```

O resultado será exibido no terminal, incluindo estatísticas por estação, tempo de execução e número de linhas processadas.

## Executando testes
Este projeto não possui testes automatizados implementados no momento. Caso deseje adicionar testes, utilize o framework de testes nativo do Go:

```bash
go test
```

## Estrutura dos arquivos
- `main.go`: Código principal em Go para processamento dos dados.
- `create.py`: Script Python para geração de dados de teste.
- `measurements.txt`: Arquivo de dados gerado para processamento.
- `data.csv`: Lista de nomes de estações meteorológicas.
- `README.md`: Arquivo de instruções.

## Licença
Licença Apache 2.0.
