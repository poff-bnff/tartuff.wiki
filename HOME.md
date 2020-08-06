Tartuffi & PÖFFi projekti suured teadmised


Kokkulepped
===========

## PUG failides:

- Otsustage kas kasutate `"` või `'` ja muutke kood. Soovitav on `'`;

- Süntaks kujule `tag#id.class(attr)`;

- Tagi atribuudid eraldada komaga;

- Muutuja omistamisel kasutad `- var`

- Tagi üherealine sisu ühele reale:
  ```
  .str_info_meta_label
       | Festival
  ```
  asemel
  ```
  .str_info_meta_label Festival
  ```
- Mitmeosalised stringide liitmised ES6 template kujule:
  ```
  /assets/img/img_articles/' + my_path + '/' + articlePic.heroImage
  ```
  asemel
  ```
  /assets/img/img_articles/${my_path}/${articlePic.heroImage}
  ```
- extends ja include juures kasutada source kaustale viitamisel `/.` Hetkel segamini `/` ja relative path `..`;

- HTML ja Pug süntaks ei ole segamini;

- inline JS viia välisesse JSi (_scripts kaustas).


## YAML failides:

- Ilma ' ja algusesse pole vaja /.

  `path: '/articles'`

- Source kataloog on `/.` Võiks mitte kasutada relative pathe.

  `articles: ../article/data.yaml`

- Mis see on? Mitmerealise väärtuse jaoks on `|`

  `filmSynopsis_et: "Seouli 8-klassi õpilase Eun-hee isiklikud läbielamised, esimene\`
