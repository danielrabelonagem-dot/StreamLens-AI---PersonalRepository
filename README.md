# StreamLens AI — Sprint 3

Bernardo Bonfim e Daniel Rabelo — Engenharia de Computação, PUC Minas.

## Objetivo

Identificar filmes e séries por título, descrição ou imagem e encontrar onde assistir. O sistema também recomenda obras semelhantes e mantém o assistente do Sprint 2.

## Como executar

1. Abra `index.html` no navegador ou execute `python -m http.server 8000` na pasta do projeto e acesse `http://localhost:8000`.
2. Insira uma [chave Gemini](https://aistudio.google.com/apikey).
3. Para consultar os provedores de streaming, insira também uma [API Key v3 do TMDB](https://www.themoviedb.org/settings/api) (opcional).
4. Informe Brasil ou o código do país (ex.: PT) e pesquise uma obra.

É necessário acesso à internet. Os modelos Gemini são configuráveis na interface; o acesso depende da conta e dos limites da API.

## Serviços de IA

- **LLM textual:** identifica obras pelo nome ou descrição e responde perguntas sobre filmes e séries.
- **Visão computacional:** analisa pôsteres e frames em JPG, PNG ou WebP (até 5 MB) para identificar a obra.
- **Embeddings:** transforma textos em vetores e compara a referência com um catálogo local de 16 obras por similaridade de cosseno. Exibe os três resultados mais próximos, sem mostrar a pontuação.

A API do TMDB complementa a identificação com dados de assinatura, aluguel e compra por país. Sem a chave, o sistema apresenta sugestões não verificadas da Gemini. O TMDB não é um serviço de IA.

## Código

O HTML, CSS e JavaScript estão em `index.html`. As funções `buscarObra()` e `identificarImagem()` identificam a obra; `mostrarObra()` apresenta o resultado e chama `consultarStreaming()` quando há chave TMDB. `recomendar()` usa `similaridade()` para ordenar as recomendações. `sendQuestion()` mantém o assistente do Sprint 2. O histórico fica em memória durante a sessão.

## Ética e limitações

A IA pode errar a identificação ou favorecer obras populares. O sistema apresenta avisos de revisão, filtra padrões de dados pessoais e restringe pedidos de pirataria. Esses filtros não são completos. Não envie informações pessoais ou imagens privadas: as entradas são processadas pelo Google e os títulos consultados pelo TMDB. As chaves não são gravadas pelo sistema. Confirme a disponibilidade nas plataformas; preços e estoque de mídia física não são consultados. O catálogo de recomendações é limitado.

Dados de streaming: TMDB / JustWatch. This product uses the TMDB API but is not endorsed or certified by TMDB.

## Uso de IA no desenvolvimento

O ChatGPT apoiou a implementação e revisão do código e da interface, incluindo visão computacional, embeddings, integração TMDB, filtros, documentação e slides. A estrutura do Sprint 2 foi aproveitada. O painel de métricas textuais foi removido no Sprint 3 por não fazer parte dos requisitos atuais. Foram solicitados ajustes para simplificar as respostas, priorizar a busca de obras e separar os resultados de streaming. A sintaxe e os fluxos com respostas simuladas foram verificados durante o desenvolvimento. A validação com APIs reais pela dupla deve ser registrada após os testes.

## Publicação

Envie `index.html`, `README.md` e `.gitignore` ao repositório. No GitHub Pages, selecione a branch `main` e a pasta raiz, se permitido. O arquivo `chaves-teste.txt` deve ficar somente no ZIP privado de entrega e nunca no GitHub. Use chaves de teste com limites de gasto e revogue-as após a avaliação.
