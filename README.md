# Site do Playando

Site estático, sem etapa de build, para `https://playando.betorpf.com.br` (é o destino do QR dos cards).

- `index.html`: página do app
- `privacidade/index.html`: política de privacidade, exclusão de dados, termos de uso, licenças e contato

## Antes de publicar

- O alias `playando@betorpf.com.br` precisa estar recebendo e-mail.
- O nome do responsável na política deve ser o mesmo da conta no Play Console.

## Publicar no GitHub Pages

O repositório `betorpf.github.io` já usa o domínio `betorpf.com.br`, e cada repositório aceita um só domínio. Por isso, este site precisa de um repositório próprio.

1. Crie um repositório público (por exemplo, `playando-site`) com o conteúdo desta pasta na raiz, incluindo `CNAME` e `.nojekyll`.
2. Em Settings > Pages, publique a partir da branch `main`, pasta `/ (root)`, e confirme o domínio `playando.betorpf.com.br`.
3. No Registro.br, na zona DNS de `betorpf.com.br`, crie um registro CNAME: nome `playando`, destino `betorpf.github.io`.
4. Quando o certificado sair, marque "Enforce HTTPS".

## Painel do Meta (depois de publicar)

Em Configurações do app > Básico:

| Campo | Valor |
| --- | --- |
| Domínios do aplicativo | `playando.betorpf.com.br` |
| URL da Política de Privacidade | `https://playando.betorpf.com.br/privacidade/` |
| URL dos Termos de Serviço | `https://playando.betorpf.com.br/privacidade/#termos` |
| URL de instruções de exclusão de dados | `https://playando.betorpf.com.br/privacidade/#exclusao` |

## No lançamento

- Em `index.html`, troque "App Android em breve" pelo link da loja, que está no comentário ao lado.
- Confira a política com o app pronto: permissões do APK, compartilhamento, backup e Stories. Ela foi escrita a partir da especificação, antes de essas partes existirem.
