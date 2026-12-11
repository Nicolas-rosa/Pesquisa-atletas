# Pesquisa de Atletas

Pequeno site estático para pesquisar atletas brasileiros usando um conjunto local de dados. A busca compara o texto digitado com o nome, a descrição e as tags de cada atleta e apresenta links de referência.

## Como executar

Não há dependências ou etapa de build. Abra `front/index.html` diretamente no navegador. Se preferir, inicie um servidor estático na raiz do repositório:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000/front/`.

## Estrutura

```text
front/
├── index.html  # Campo de busca e área de resultados
├── app.js      # Filtragem da lista
├── dados.js    # Dados locais dos atletas
└── style.css   # Estilos da página
```

Os resultados vêm de `front/dados.js`; não há conexão com um serviço externo. Atualize os dados e os links conforme necessário.