# 🦠 Painel Interativo COVID-19 Brasil

Um painel de visualização de dados desenvolvido em **Python com Dash e Plotly**, que apresenta a evolução da COVID-19 no Brasil de forma **interativa, dinâmica e visualmente moderna**.  
O projeto exibe informações atualizadas por **estado** e para o **país inteiro**, incluindo casos confirmados, óbitos e recuperados, além de um **mapa interativo** e **gráficos temporais**.

![alt text](image.png)

---

## 🚀 Tecnologias Utilizadas

- 🐍 **Python 3.x**
- 📊 **Dash** — Framework para dashboards interativos
- 💎 **Dash Bootstrap Components (dbc)** — Estilo e responsividade
- 📈 **Plotly Express & Graph Objects** — Visualizações e gráficos
- 🧮 **Pandas & NumPy** — Manipulação e análise de dados
- 🗺️ **Mapbox + GeoJSON** — Mapa interativo dos estados brasileiros

---

## 📊 Funcionalidades

- Mapa do Brasil com **dados por estado** e **escala de cores dinâmica**
- Gráficos interativos com evolução de casos, óbitos e recuperações
- Filtros por **data** e **estado**
- Indicadores em **cards dinâmicos** mostrando totais e novos casos
- Interface moderna com o tema **Cyborg (Bootstrap Dark)**
- Atualização automática conforme seleção no mapa

---

## 🧰 Estrutura do Projeto

📦 covid19-dashboard
┣ 📂 assets/
┃ ┗ logo_dark.png
┣ 📂 geojson/
┃ ┗ brazil_geo.json
┣ 📜 df_states.csv
┣ 📜 df_brasil.csv
┣ 📜 .mapbox_token
┣ 📜 app.py
┗ 📜 README.md

---

## ⚙️ Instalação e Execução

Siga os passos abaixo para rodar o painel localmente:

bash

# 1️⃣ Clone este repositório

git clone https://github.com/seuusuario/painel-covid19-dash.git

# 2️⃣ Acesse o diretório

cd painel-covid19-dash

# 3️⃣ Crie e ative um ambiente virtual (opcional, mas recomendado)

python -m venv venv
source venv/bin/activate # (Linux/Mac)
venv\Scripts\activate # (Windows)

# 4️⃣ Instale as dependências

pip install dash dash-bootstrap-components plotly pandas numpy

# 5️⃣ Execute o servidor

python app.py
Após isso, o painel estará disponível em:

http://localhost:8051
🌍 Demonstração
O painel exibe:

Mapa coroplético mostrando a intensidade dos casos por estado

Gráfico de linha ou barras para evolução dos dados

Indicadores numéricos atualizados conforme a data e o estado selecionados

💡 Clique em qualquer estado no mapa para filtrar os dados locais.

💡 Possíveis Extensões
Atualização automática com dados da API do Ministério da Saúde

Adição de filtros por região e faixa etária

Exportação de gráficos em PDF ou CSV

Painel comparativo entre estados

Versão hospedada em Render, Heroku ou Streamlit Cloud

👨‍💻 Autor
Marques Christmann
Desenvolvedor Full-Stack | Cientista de Dados
GitHub | LinkedIn

🪪 Licença
Este projeto está licenciado sob a MIT License.
Sinta-se livre para estudar, modificar e compartilhar.
