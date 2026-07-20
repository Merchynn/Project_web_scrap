# Marketplace Book Scraping Prototype

Protótipo em Python e Selenium para pesquisar livros em um marketplace, coletar links de produtos e extrair atributos estruturados das páginas.

## Objetivo

O projeto explora automação de navegação em páginas dinâmicas e coleta de informações como:

- nome do livro;
- ISBN;
- preço cheio e promocional;
- ano de publicação;
- URL da capa;
- editora, autor e outras características disponíveis.

## Status

**Protótipo de estudo.** O código demonstra técnicas de automação e tratamento de páginas dinâmicas, mas não deve ser considerado um scraper de produção.

## Arquivo

- `Ext.py`: pesquisa produtos, coleta URLs, visita páginas individuais e tenta extrair os atributos.

## Tecnologias

- Python 3;
- Selenium;
- Chrome WebDriver;
- webdriver-manager;
- pandas;
- JavaScript executado pelo navegador.

## Instalação

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/macOS
source .venv/bin/activate

pip install -r requirements.txt
```

É necessário ter o Google Chrome instalado.

## Execução

```bash
python Ext.py
```

A busca está atualmente configurada diretamente no código.

## Técnicas demonstradas

- espera explícita com `WebDriverWait`;
- seletores XPath e classes CSS;
- extração de links por JavaScript;
- fallback para elementos Selenium;
- tratamento de `StaleElementReferenceException`;
- visita sequencial às páginas;
- captura tolerante de atributos ausentes;
- estruturação dos resultados em DataFrame.

## Limitações

- seletores dependem da estrutura atual do site e podem quebrar;
- o código inicializa mais de uma sessão do navegador;
- busca, coleta e exportação estão concentradas em um único arquivo;
- existem placeholders e trechos experimentais;
- não há controle formal de paginação, concorrência ou retomada;
- não há testes automatizados;
- o uso deve respeitar termos do site, limites de acesso e legislação aplicável.

## Evolução recomendada

- parametrizar termo de busca e quantidade de páginas;
- separar coleta de links e extração de detalhes;
- centralizar seletores em configuração;
- implementar logs e persistência incremental;
- adicionar tratamento de paginação e limites de requisição;
- usar dados simulados em testes;
- revisar se existe uma API oficial antes de automatizar o navegador.

## Uso responsável

Automação de páginas pode gerar carga indevida ou violar termos de uso. Utilize frequências moderadas, não contorne mecanismos de proteção e prefira APIs oficiais quando disponíveis.