# Victor Games

Exercicio do curso de Desenvolvedor FullStack do Senai.

Desenvolvido por Victor Vasconcelos.

Aplicacao web em Angular 15 para vitrine de games, com paginas de inicio, menu, login e rodape.

## Requisitos
- Node 18 LTS recomendado (Node 24 gera aviso de suporte no Angular 15).
- npm instalado.

## Como executar em desenvolvimento
1. Instale as dependencias:
	```bash
	npm install
	```
2. Suba o servidor de desenvolvimento:
	```bash
	npx ng serve
	```
3. Acesse http://localhost:4200/ no navegador.

## Scripts disponiveis
- `npm start`: executa `ng serve`.
- `npm run build`: gera o build em `dist/`.
- `npm test`: roda testes unitarios (Karma/Jasmine).

## Estrutura principal
- `src/app/menu`: cabecalho e navegacao.
- `src/app/login`: tela de login (mock, sem backend real).
- `src/app/inicio`: pagina inicial e banners.
- `src/app/rodape`: rodape do site.
- `src/styles.css`: estilos globais e complementos de componentes.

## Observacoes
- Se nao tiver Angular CLI global, use `npx ng ...` na raiz do projeto.
- Ajuste endpoints de API quando integrar a um backend real.

## Licenca
Uso educacional.
