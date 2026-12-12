# Publicar uma versão nova da Action

A **RTCloud Deploy** já está no ar:

- Repositório: https://github.com/RTPySystems/rtcloud-deploy
- Marketplace: https://github.com/marketplace/actions/rtcloud-deploy
- Documentação: https://docs.rtcloud.com.br/github-action

O cliente usa:

```yaml
uses: RTPySystems/rtcloud-deploy@v1
```

As tags `v1.0.0` e `v1.1.0` (fixas) e `v1` (móvel) já existem. Este guia serve para as próximas versões.

Se um dia a Action for para a organização `rtcloud-br`, use **Settings → Transfer ownership**. O GitHub redireciona `RTPySystems/rtcloud-deploy` para o endereço novo, então os workflows dos clientes continuam funcionando. Mesmo assim, atualize o README.

## 1. Conferir tudo localmente

```bash
npm ci
npm run all
```

`npm run all` gera o `dist/` de novo e roda os testes. No Windows, 2 testes são pulados (link simbólico e bit de execução) e rodam no CI em Linux.

## 2. Versão e commit

1. Mexa em `src/`, rode `npm run all` e commite `src/` **e** `dist/` juntos.
2. Suba a versão no `package.json` (`1.0.1` para correção, `1.1.0` para novidade compatível).

## 3. Tags

Use a tag exata (`v1.0.1`), que nunca muda, e mova a tag móvel (`v1`), que os clientes usam:

```bash
git tag -a v1.0.1 -m "v1.0.1"
git push origin v1.0.1
git tag -f v1 v1.0.1
git push -f origin v1
```

## 4. Release e Marketplace

1. Em **Releases → Draft a new release**, escolha a tag exata (`v1.0.1`).
2. Marque **Publish this Action to the GitHub Marketplace**.
3. **Primary category:** Deployment. **Another category:** Continuous integration.
4. Publique a release.

Mudança que quebra quem já usa (entrada renomeada, comportamento novo por padrão) vira `v2.0.0` e uma tag `v2` nova. Nunca mova a `v1` para ela.

Considere uma regra de tag em **Settings → Rules → Rulesets** que impeça apagar ou mover as tags `v1.x.y`.

## Dependências

| Pacote | Versão fixada | Para quê | Publicada em |
| --- | --- | --- | --- |
| `fflate` | 0.8.3 | escrever o .zip | 16/05/2026 |
| `ignore` | 7.0.17 | regras do `.gitignore` / `.rtcloudignore` | 25/11/2026 |
| `@vercel/ncc` | 0.45.0 (só no build) | juntar tudo em `dist/index.js` | 13/08/2026 |

Nenhuma tem script de instalação, e o `.npmrc` desliga scripts (`ignore-scripts=true`). A `fflate@0.8.4` saiu em 07/12/2026 e ficou de fora de propósito: a regra é usar versões com pelo menos duas semanas. Para atualizar, troque a versão no `package.json`, rode `npm install`, `npm run all` e confira o `npm audit`.
