# Spazio Velluto

Site de página única (single page) do salão de beleza **Spazio Velluto**, da cabeleireira **Raissa Fischer**. O objetivo é apresentar os serviços e os preços e levar a cliente direto para o WhatsApp para agendar.

## Visão geral

- Página única com rolagem suave entre as seções.
- Visual claro, minimalista e feminino, com destaques em verde petróleo.
- Responsivo: funciona em celular, tablet e computador.
- Agendamento pelo WhatsApp, com mensagem pronta.

## Seções da página

| Seção | Conteúdo |
| --- | --- |
| Início | Nome do salão e botões "Agendar horário" e "Conheça nosso trabalho" |
| Atendimento | Horário de atendimento (segunda a sexta, 08h às 20h), endereço e WhatsApp |
| Serviços | Oito serviços em três grupos (Escova e corte; Tratamentos capilares; Progressiva e Botox), cada um com preço e botão "Agendar". O Tratamento de Luxo é um card em destaque, com borda em verde petróleo, fundo diferenciado e preço maior |
| Antes e depois | Foto do resultado final, logo depois dos serviços e antes do agendamento |
| Agendamento | Formulário (nome, serviço, data, horário e observação) que gera a mensagem do WhatsApp. O horário desejado aceita das 08:00 às 20:00, inclusive |
| Contato | Endereço, WhatsApp, Instagram e botão "Como chegar" (Google Maps) |
| Rodapé | Links para Instagram, WhatsApp e contato |

Também há três botões flutuantes: **Como me encontrar** (Google Maps), **Instagram** e **WhatsApp**.

## Tecnologias

- HTML5, CSS3 e JavaScript puro, sem frameworks e sem etapa de build.
- Tudo em um único arquivo, `index.html`: o CSS e o JavaScript ficam dentro dele.
- Fontes **Inter** (todo o site) e **Cormorant Garamond** (nome do salão na página inicial), carregadas do Google Fonts (é preciso internet para elas aparecerem; sem conexão o navegador usa uma fonte substituta).
- Ilustrações em SVG dentro do próprio código. As fotos e os vídeos ficam na raiz do repositório, em formato original (JPEG e MP4).

## Estrutura do projeto

```
spazio-velluto/
├── index.html                                   # o site inteiro (HTML, CSS e JavaScript)
├── README.md                                    # este arquivo
├── foto 1.jpeg  foto 2.jpeg  foto 3.jpeg  foto 4.jpeg
└── vídeo 1.mp4  vídeo 2.mp4  vídeo 3.mp4  vídeo 4.mp4
```

## Paleta de cores

| Cor | Código | Uso |
| --- | --- | --- |
| Branco quente | `#FAF9F6` | Fundo predominante |
| Bege muito claro | `#F1EEE7` | Fundos alternados |
| Verde-água suave | `#DDEFE8` | Faixas e detalhes em fundos |
| Verde petróleo | `#064B4D` | Botões, destaques e rodapé |
| Grafite esverdeado | `#263536` | Textos principais |
| Cinza suave | `#7B8580` | Contornos e detalhes discretos |

Os parágrafos secundários usam `#5E6A65`, um tom um pouco mais escuro que o cinza suave, para manter o contraste mínimo de leitura.

## Como funciona o WhatsApp

- Todos os links usam o formato `https://wa.me/5547984203311`.
- Os botões "Agendar" de cada serviço rolam até a seção de agendamento e já escolhem aquele serviço no formulário.
- O formulário de agendamento monta a mensagem com os dados preenchidos e abre o WhatsApp em uma nova aba.
- O botão flutuante e o botão "Chamar no WhatsApp" abrem a conversa com a mensagem "Olá, tudo bem? Gostaria de conhecer o seu trabalho".

## Como editar

Abra o `index.html` em um editor de texto e procure por:

- **Número do WhatsApp:** `5547984203311`. Ele aparece em vários links e na constante `WHATSAPP_NUMBER`, no final do arquivo. Troque em todos os lugares.
- **Preços:** aparecem uma única vez, na lista de serviços (`.menu-row`), sem centavos (por exemplo, `R$ 80`).
- **Horário do agendamento:** os limites estão no campo `#horarioDesejado` (`min` e `max`) e na validação no final do arquivo (`horaOk`).
- **Serviços:** cada grupo é um bloco `.grupo` na seção `#servicos`, e cada serviço é uma linha `.menu-row`. Para incluir um serviço, copie uma linha existente e ajuste nome, preço e `data-service`. Inclua também o serviço na lista do formulário (`#servico`).
- **Card de destaque:** o Tratamento de Luxo usa a classe `.luxo`, no CSS e na lista de serviços.
- **Horário e endereço:** seções "Atendimento" e "Contato". O endereço também está nos links do Google Maps.
- **Instagram:** `instagram.com/spazio.velluto`.
- **Fotos e vídeos dos serviços:** cada serviço (`.menu-row`) tem um bloco `<div class="thumbs">` com uma miniatura quadrada. As fotos aparecem com zoom ao passar o cursor e, no celular, ampliam com o gesto de pinça. Os vídeos tocam sozinhos, sem som e em loop, e pausam quando saem da tela. Para incluir outro, copie um bloco `<span class="thumb">`, envie o arquivo para a raiz do repositório e ajuste o caminho. No endereço do arquivo, o espaço vira `%20` (por exemplo, `foto%201.jpeg`) e o `í` de "vídeo" vira `%C3%AD`. Os arquivos precisam ter exatamente o mesmo nome que está no `index.html`.
- **Antes e depois:** seção `#galeria`, entre os serviços e o agendamento.
- **Se os vídeos não aparecerem:** confira se os arquivos estão na raiz do repositório com os nomes `vídeo 1.mp4` a `vídeo 4.mp4`. O site tenta três grafias do nome (com acento normal, com acento decomposto, comum em arquivos criados no Mac, e sem acento: `video 1.mp4`). Para testar, abra no navegador `https://raissafischer.github.io/site.spazio/v%C3%ADdeo%201.mp4`: se o vídeo abrir, o arquivo está certo.
- **Cores:** variáveis no início do CSS, em `:root`.

## Como publicar

### GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `spazio-velluto`).
2. Envie `index.html` e `README.md` para a raiz do repositório.
3. Vá em **Settings > Pages**.
4. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
5. Aguarde alguns minutos. O site ficará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/` (neste projeto: `https://raissafischer.github.io/site.spazio/`).

Para atualizar o site depois, substitua o `index.html` no repositório e faça o commit.

### Netlify

1. Acesse [netlify.com](https://www.netlify.com) e entre na sua conta.
2. Em **Sites**, escolha **Add new site > Deploy manually**.
3. Arraste a pasta do projeto (com `index.html`) para a área de upload.
4. O site fica no ar em um endereço do Netlify, e é possível conectar um domínio próprio nas configurações do site.

## Contato do salão

- **WhatsApp:** +55 47 98420-3311
- **Instagram:** [@spazio.velluto](https://www.instagram.com/spazio.velluto/)
- **Endereço:** Rua Conde de Passé, 47 — Fortaleza, Blumenau - SC
- **Atendimento:** segunda a sexta, 08h às 20h
