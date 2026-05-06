# Web Crawler Ético – Trabalho Laboratorial

Crawler simples em Python para navegar em páginas web, extrair títulos e ligações, respeitando `robots.txt`, atrasos entre pedidos e limites de páginas. Os dados são guardados num único ficheiro JSON.

## Funcionalidades (de acordo com os requisitos do enunciado)

- Acede a uma página inicial e extrai:
  - **Título** da página  
  - **Todos os links** (tags `<a href="">`)
- Visita até **N páginas** (definido pelo utilizador)
- Evita visitar a mesma página duas vezes (controlo por conjunto `visitadas`)
- Respeita as regras éticas exigidas:
  - Lê o ficheiro `robots.txt` de cada domínio
  - Aplica um **delay** entre pedidos (1 segundo ou o valor indicado no `robots.txt`)
  - Identifica-se com um **User‑Agent** próprio (`MeuCrawlerEducacional/1.0`)
- **Opção adicional**: ficar apenas dentro do mesmo domínio da URL inicial (`mesmo_dominio=True`)
- Guarda os resultados num ficheiro `crawler_resultados.json` (formato pedido no enunciado)

## Tecnologias utilizadas

- Python 3.x
- `requests` – para obter o conteúdo das páginas
- `beautifulsoup4` – para analisar HTML e extrair título/links
- `urllib.robotparser` – para interpretar `robots.txt`
- `urllib.parse` – para normalizar URLs
- `time` – para os atrasos entre pedidos
- `json` – para guardar os resultados

## Instalação

Instalado:
pip install requests beautifulsoup4
