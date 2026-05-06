Crawler_Lab

Crawler simples em Python para navegar em páginas web, extrair títulos e ligações, respeitando `robots.txt`, atrasos entre pedidos e limites de páginas. Os dados são guardados num único ficheiro JSON.
Funcionalidades:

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

Tecnologias

- Python 3.x
- `requests` – para obter o conteúdo das páginas
- `beautifulsoup4` – para analisar HTML e extrair título/links
- `urllib.robotparser` – para interpretar `robots.txt`
- `urllib.parse` – para normalizar URLs
- `time` – para os atrasos entre pedidos
- `json` – para guardar os resultados

Instalação
Instalado:
pip install requests beautifulsoup4

Aviso legal
Este crawler foi desenvolvido para fins académicos no âmbito de um trabalho laboratorial. O utilizador é o único responsável por verificar os termos de serviço de cada site e por garantir que a atividade de rastreio é permitida e respeita a legislação de proteção de dados (RGPD, etc.).
