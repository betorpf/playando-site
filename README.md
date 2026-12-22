# Site do Playando

Site estático, sem etapa de build, para `https://playando.betorpf.com.br` (é o destino do QR dos cards).

- `index.html`: página do app
- `exclusao/index.html`: instruções de exclusão de dados, com endereço próprio para o painel do Meta. O texto repete a seção da política; mude os dois juntos
- `privacidade/index.html`: política de privacidade, exclusão de dados, termos de uso, licenças e contato

## Publicação

No ar desde 22/12/2026, pelo GitHub Pages do repositório público `betorpf/playando-site` (branch `main`, pasta `/`), com HTTPS obrigatório. O DNS é um CNAME `playando` para `betorpf.github.io`, no Registro.br.

A fonte é esta pasta. Para atualizar o site, copie o conteúdo dela para a raiz daquele repositório, incluindo `CNAME` e `.nojekyll`, e faça o push.

O nome do responsável na política deve ser o mesmo da conta no Play Console.

## Painel do Meta

Em Configurações do app > Básico:

| Campo | Valor |
| --- | --- |
| Domínios do aplicativo | `playando.betorpf.com.br` |
| URL da Política de Privacidade | `https://playando.betorpf.com.br/privacidade/` |
| URL dos Termos de Serviço | `https://playando.betorpf.com.br/privacidade/#termos` |
| URL de instruções de exclusão de dados | `https://playando.betorpf.com.br/exclusao/` |

## No lançamento

- Em `index.html`, troque "App Android em breve" pelo link da loja, que está no comentário ao lado.
- Confira a política com o app pronto: permissões do APK, compartilhamento, backup e Stories. Ela foi escrita a partir da especificação, antes de essas partes existirem.
