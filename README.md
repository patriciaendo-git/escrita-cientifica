# Escrita Científica · UPE Caruaru

Site com os materiais da disciplina de Escrita Científica da Profa. Patricia Takako Endo (dotLAB · Universidade de Pernambuco).

Endereço: https://patriciaendo-git.github.io/escrita-cientifica/

## Organização

```
index.html                 página da disciplina, com todas as aulas
logo.png                   logo do dotLAB
upe.png                    logo da Universidade de Pernambuco (topo das páginas, ao lado da logo do dotLAB)
aulas/<aula>/              os materiais de uma aula: material da aula (apresentação interativa) e material de estudo (PDF)
```

## Publicar pela primeira vez

1. Crie o repositório `escrita-cientifica` (público) na conta patriciaendo-git.
2. Em **Add file → Upload files**, arraste todo o conteúdo desta pasta (não a pasta em si) e confirme com a mensagem de commit.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em um ou dois minutos, o site estará no endereço acima.

## Publicar um material novo

1. Envie os arquivos da aula para `aulas/<aula>/` (Add file → Upload files, navegando até a pasta).
2. Em `index.html`, procure a lista `AULAS` e preencha o material da aula:
   - material da aula (apresentação interativa): `aula:{pagina:"aulas/<aula>/<tema>-material-da-aula.html", ver:"Versão 1 · mês de ano"}`
   - vídeo: `video:{link:"https://www.instagram.com/p/..."}`
   - material de estudo em PDF: `apostila:{arq:"aulas/<aula>/<tema>-material-de-estudo.pdf", pag:14, ver:"Versão 1.0 · mês de ano"}`
   - material de apoio em PDF (ex.: guia de leitura de um artigo): `apoio:{arq:"aulas/<aula>/<arquivo>.pdf", pag:7, ver:"Versão 1.0 · mês de ano"}`
   - aula com dois vídeos: `video:{link:"…", link2:"…"}` (aparecem os botões Vídeo 1 e Vídeo 2).
   - material previsto, ainda sem arquivo: `{}` (aparece como “Em preparação”); material que não existe na aula: `null`.
3. Para mudar as aulas ou os blocos, edite as listas `AULAS` e `GRUPOS` no mesmo arquivo. Os encontros do **Divã acadêmico** (conversas fora da sequência das aulas) ficam na lista `DIVA`, e as aulas do bloco **Vida acadêmica** (carreira de quem pesquisa) ficam na lista `VIDA`, no mesmo formato.
4. Para atualizar um arquivo, envie com o mesmo nome e mude a versão em `ver`.

## Mudar o semestre

No início de cada oferta, abra `index.html`, procure a linha `const SEMESTRE = "2027.1";` (logo depois do cabeçalho) e troque pelo semestre da nova turma, por exemplo `"2027.2"`. O selo "Turma 2027.1" no topo do site muda sozinho. A linha "Graduação e pós-graduação", logo abaixo, indica os níveis em que a disciplina é oferecida. Os materiais das aulas não precisam ser alterados.
