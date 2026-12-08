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

## Convite opcional para o Google Calendar

No passo final de `agenda.html`, o cliente pode escolher, de forma opcional e desmarcada por padrão, receber um convite para adicionar o atendimento à própria agenda.

- O formulário envia o campo booleano `consentimentoAgenda` à API.
- A API v24 grava o consentimento e o estado do convite nas colunas T, U e V da aba `Agendamentos`, preservando a coluna S existente.
- Quando há consentimento, o Apps Script cria o evento no calendário padrão da conta que executa o Web App e envia o convite ao e-mail informado pelo cliente.
- O compromisso só aparece na agenda pessoal do cliente depois que ele aceita o convite.
- A integração exige autorização do serviço Google Calendar e implantação do Web App para executar como a conta proprietária do script.

A ativação deste recurso depende da publicação da API v24 no Google Apps Script. Não mescle este PR antes de atualizar e autorizar a API.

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

Não armazene senhas, tokens administrativos ou chaves privadas no repositório. Se alguma credencial já foi publicada no histórico do Git, faça a rotação dessa credencial.
