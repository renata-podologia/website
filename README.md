# Levità Podologia

Site institucional da clínica Levità Podologia.

## Site publicado

https://renata-podologia.github.io/website/

## Tecnologias

- HTML
- CSS
- JavaScript
- Google Apps Script
- Google Planilhas

## Configuração central da API

O endereço do Google Apps Script fica centralizado no arquivo **`api-config.js`**, na raiz do projeto.

As páginas que utilizam a API carregam esse arquivo antes do próprio código JavaScript:

- `agenda.html`
- `admin.html`
- `agendamento.html`
- `agendamendo_bkp.html`

O arquivo disponibiliza o endereço em `window.LEVITA_API_URL` e a identificação da versão em `window.LEVITA_API_VERSION`.

### Como trocar o endereço da API

1. Abra `api-config.js`.
2. Altere somente o valor de `window.LEVITA_API_URL`.
3. Salve e publique a alteração no GitHub.
4. Atualize o site no navegador com Ctrl + F5.

Não coloque tokens administrativos, senhas, chaves privadas ou outras credenciais nesse arquivo. Ele é carregado pelo navegador e seu conteúdo é público.

## Estrutura principal

- `index.html`: página inicial.
- `agenda.html`: formulário de agendamento.
- `admin.html`: painel administrativo.
- `obrigado.html`: confirmação apresentada ao paciente.
- `api-config.js`: endereço central da API.
- `css/`: folhas de estilo.
- `js/`: scripts auxiliares.
- `images/`: imagens do site.
- `videos/`: vídeos institucionais.

## Vídeo

https://raw.githubusercontent.com/renata-podologia/website/main/videos/video1.mp4

## Segurança

Não armazene senhas administrativas, tokens ou credenciais no README, em arquivos JavaScript públicos ou no histórico do repositório. Utilize as propriedades protegidas do Google Apps Script ou os mecanismos de secrets do ambiente apropriado.
