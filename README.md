# Rastreador de Satélites por Cidade

## Descrição
Este projeto em Python permite rastrear a próxima passagem de um satélite visível sobre uma cidade informada pelo usuário. O programa converte o nome da cidade em coordenadas geográficas e utiliza dados de órbita de satélites para calcular quando um deles estará visível nas próximas 24 horas.

## Funcionalidades
- Recebe o nome de uma cidade digitada pelo usuário.
- Converte o nome da cidade em latitude e longitude.
- Carrega dados orbitais de satélites a partir da internet.
- Calcula a próxima passagem de um satélite sobre a localização informada.
- Exibe o nome do satélite, horário da próxima passagem e coordenadas aproximadas.

## Tecnologias Utilizadas
- Python
- Biblioteca skyfield
- Biblioteca geopy  
- Dados de satélites fornecidos pelo Celestrak

## Requisitos
Antes de executar o programa, instale as dependências necessárias:
pip install skyfield geopy

## Clone este repositório ou copie o código para um arquivo Python.
git clone https://github.com/seu-usuario/sat-tracker.git
cd sat-tracker

## Execute o script:
python rastreador_de_satélite.py

## Digite o nome da cidade quando solicitado.
Exemplo:
Digite a cidade para rastrear o satélite: Curitiba

## Funcionamento do Código
1. Entrada da Cidade:
O usuário informa o nome da cidade que deseja observar.

2. Conversão para Coordenadas:
A biblioteca geopy utiliza o serviço Nominatim para transformar o nome da cidade em latitude e longitude.

3. Carregamento dos Satélites:
O programa baixa automaticamente os dados TLE (Two-Line Element) do site Celestrak, que contém informações orbitais de estações espaciais e satélites.

4. Cálculo de Passagem:
Usando a biblioteca skyfield, o programa calcula eventos de visibilidade do satélite nas próximas 24 horas.

5. Exibição do Resultado:
O programa mostra:

- Nome do próximo satélite visível

- Data e horário da próxima passagem

- Coordenadas aproximadas do ponto sub-satélite

- Horário estimado em que o satélite deixará de ser visível

## Exemplo de Saída
Digite a cidade para rastrear o satélite: São Paulo
Rastreando satélites sobre São Paulo...
Próximo satélite visível sobre São Paulo: ISS (ZARYA)
próxima passagem do satélite sobre São Paulo dia: 2026-03-13 21:15:00
em coordenadas: -23.55°N -46.63°E
se põe em 2026-03-13 21:25:00

## Fonte dos Dados Orbitais
Os dados orbitais utilizados no projeto são obtidos de:
https://celestrak.com/NORAD/elements/stations.txt
