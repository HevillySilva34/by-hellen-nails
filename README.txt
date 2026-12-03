# By Hellen Nails — Landing page

## Como executar
1. Extraia o arquivo ZIP.
2. Abra a pasta `by-hellen-nails`.
3. Abra `index.html` no navegador. Para uma experiência melhor, use a extensão Live Server do VS Code.

## O que está incluído
- Landing page responsiva para desktop e celular.
- Identidade visual baseada na logo e na paleta informada:
  - Principal: `#3B125C`
  - Secundária: `#653A83`
  - Apoio: `#C2AAD2`
  - Fundo: `#F0E4F8`
  - Neutro: `#FFFFFF`
  - Contraste: `#160B20`
- Seções de apresentação, serviços, combos, inspirações, agenda e contato.
- Menu mobile, links de navegação, CTA e atalho flutuante para WhatsApp.
- Calendário de dezembro de 2026.
- Datas sem atendimento: 06, 15, 24, 25, 30 e 31.
- Datas previamente ocupadas: 10, 16 e 20 (bloqueadas integralmente porque não foram informados os horários já reservados).
- Seleção de serviço, horário e atendimento a domicílio.
- Formulário que prepara uma mensagem com os dados e abre o WhatsApp `11 99540-5664`.
- Bloqueio local dos horários solicitados usando `localStorage`.

## Limitação importante do agendamento
Esta entrega é um front-end funcional para demonstração e uso local. O bloqueio salvo em `localStorage` existe somente no navegador/dispositivo em que a solicitação foi feita. Ele **não sincroniza reservas entre clientes ou dispositivos**. Além disso, o clique no botão abre o WhatsApp com a solicitação; a confirmação ainda depende da profissional.

Para disponibilizar agendamento profissional real, com bloqueio simultâneo para todas as clientes, será necessário:
1. Criar um backend e banco de dados (por exemplo, Supabase).
2. Salvar cada solicitação com data, horário, serviço, nome e status.
3. Validar disponibilidade no servidor antes de aceitar a reserva (evita duas clientes pegarem o mesmo horário).
4. Criar uma área administrativa para a profissional confirmar, cancelar ou bloquear horários.
5. Configurar regras de segurança e política de privacidade.

A taxa de atendimento a domicílio não foi definida. Por isso, o site informa que ela será combinada diretamente pelo WhatsApp, sem inventar um valor.

## Personalização
- Horários disponíveis: edite o array `HOURS` em `script.js`.
- Dias fechados e já ocupados: edite `CLOSED_DAYS` e `PREBOOKED_DAYS` em `script.js`.
- Telefone: edite `WHATSAPP_NUMBER` em `script.js` e os links `wa.me` no `index.html`.
- Valores e textos: edite as opções do formulário e os cards em `index.html`.
