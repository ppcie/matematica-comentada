# Matemática Comentada — piloto

Projeto estático Astro, destinado a `ppcie/matematica-comentada`. Contém uma reconstrução didática piloto da questão 01, não uma transcrição integral auditada da conversa. O acervo privado e o PDF de 620 páginas não devem ser copiados para este repositório público.

## Requisitos
Node.js 24 LTS, Git e VS Code. Na raiz do projeto:

```sh
npm install
npm run dev
npm run build
npm run preview
```

Abra a URL apresentada pelo Astro (normalmente `http://localhost:4321/matematica-comentada/`). Pare o servidor com Ctrl+C antes de iniciar outro comando.

## Conteúdo
- `src/content/questao-01.md`: texto e equações.
- `src/pages/colegio-naval/1998-1999/questao-01.astro`: página, ilustração e simulador.
- `src/layouts/Base.astro`: identidade visual.
- `public/diagramas/`: SVGs.
- `.github/workflows/deploy.yml`: publicação automática.

## Publicação
Crie o repositório público `matematica-comentada` na conta `ppcie`, envie a branch `main` incluindo `package-lock.json`, e escolha Settings > Pages > Source > GitHub Actions. Execute o workflow manualmente se o primeiro push ocorreu antes de habilitar Pages. Ajuste `site` e `base` no astro.config.mjs se usar outra conta ou nome. Confira os direitos de reprodução dos enunciados/figuras antes da publicação definitiva.
