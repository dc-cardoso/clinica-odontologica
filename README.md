# Gestão de Clínica Odontológica — sistema web completo

Sistema de gestão (ERP) para clínica odontológica, em um único arquivo
`index.html`, hospedado como página estática (GitHub Pages ou servidor da
clínica) com banco de dados e login no **Firebase** (plano gratuito Spark).
Toda a equipe acessa pelo mesmo link, no celular ou no computador, com os
dados sincronizados em tempo real.

## Módulos

- **Painel do dia** — atendimentos de hoje e alertas (recebíveis vencidos,
  estoque baixo, itens vencendo, trabalhos de laboratório atrasados,
  WhatsApp pendente, aniversariantes).
- **Agenda** — visão semanal por dentista, bloqueio de conflito de horário,
  status (agendado, confirmado, atendido, faltou, cancelado) e confirmação
  por WhatsApp.
- **Pacientes** — cadastro completo (contato com WhatsApp, convênio,
  anamnese, alergias, consentimento LGPD para mensagens) e ficha do paciente.
- **Prontuário** — odontograma clicável (32 dentes) e evolução clínica.
  Visível só para dentistas e administrador.
- **Tratamentos e orçamentos** — plano com procedimentos da tabela,
  desconto, parcelamento, aprovação com geração automática das parcelas no
  financeiro e impressão do orçamento.
- **Financeiro** — contas a receber e a pagar, baixa com forma de pagamento
  (Pix, cartão, boleto, dinheiro, convênio), inadimplência, fluxo de caixa
  de 6 meses e comissões por dentista.
- **Estoque** — materiais com estoque mínimo, validade, custo, fornecedor e
  movimentações de entrada/saída.
- **Laboratório** — pipeline de trabalhos protéticos (enviado → em produção
  → retornou → instalado), prazos, custo e alerta de atraso.
- **Documentos** — atestado odontológico, receituário, declaração de
  comparecimento, orçamento e encaminhamento, com logo e papel timbrado da
  clínica, prontos para imprimir ou baixar. **Só dentistas cadastrados
  assinam** (nome + CRO).
- **Notas fiscais (NFS-e)** — emissão com geração do RPS em XML e controle
  de status. A transmissão definitiva à prefeitura depende do certificado
  digital da clínica e da integração com o município.
- **WhatsApp (automação)** — fila automática gerada a partir da agenda e dos
  cadastros: confirmação de atendimento (véspera), lembrete de retorno/
  limpeza, cobrança de vencidos e aniversário. Só para pacientes que
  autorizaram, sem duplicar mensagens. Envio assistido pelo WhatsApp da
  clínica, com registro da resposta confirmando a agenda. Os campos da API
  oficial da Meta (número, Phone Number ID, WABA ID) ficam nas
  configurações, prontos para o disparo 100% automático.
- **Relatórios** — faturamento, inadimplência, pacientes novos, taxa de
  faltas, produção e comissão por dentista, faturamento por procedimento.
- **Configurações** — dados da clínica, logo, papel timbrado, tabela de
  procedimentos (padrão com 18 itens, preços editáveis), convênios, modelos
  de mensagem, dados da API do WhatsApp, equipe e backup.

## Perfis de acesso

| Perfil | Acesso |
|---|---|
| **Administrador** | Tudo: configurações, equipe, financeiro gerencial, relatórios e backup. **Nunca aparece nas listas clínicas** (atendimento, documentos, laboratório, tratamentos, produção) — ele não atende pacientes nem assina documentos. |
| **Dentista** | Agenda própria, pacientes, prontuário/odontograma, tratamentos, documentos (assina com nome e CRO), produção e comissão próprias. |
| **Recepção** | Agenda, cadastro de pacientes, confirmações de WhatsApp, recebimentos e notas fiscais. Não vê prontuário detalhado nem financeiro gerencial. |

## Login e usuários (segurança)

- Login por **e-mail e senha do Firebase Authentication**, conferido pelo
  servidor do Google. **Nenhuma senha fica neste código** nem no banco de
  dados — os perfis guardam só nome, e-mail, cargo e, para dentistas,
  especialidade/CRO/comissão.
- **Não existe cadastro público.** Só o administrador logado cria contas, em
  **Configurações → Equipe e acessos**, informando nome, e-mail, senha
  temporária e cargo. A pessoa troca a senha em "Esqueci minha senha".
- "Esqueci minha senha" envia link de redefinição por e-mail.
- Desativar um usuário bloqueia a entrada dele no sistema. Para bloquear o
  login por completo, apague também a conta no console do Firebase
  (**Authentication → Users**). Remover o perfil no sistema não apaga a
  conta do Firebase.
- As regras do Firestore permitem leitura/escrita **somente para usuários
  logados** (`request.auth != null`). Dado de paciente é dado sensível
  (LGPD): nunca compartilhe o link com senhas fracas nem cadastre pessoas
  de fora da equipe.

## Primeiro acesso (configuração inicial)

1. Abra o `index.html` e, no bloco **CONFIGURAÇÃO** no início do script,
   troque `ADMIN_EMAIL` pelo e-mail real do administrador da clínica.
2. No [console do Firebase](https://console.firebase.google.com), projeto
   **clinica-odontologica-42190**, vá em **Authentication → Users → Add
   user** e crie a conta com esse mesmo e-mail e uma senha forte.
3. Publique o arquivo (veja abaixo) e entre com esse e-mail e senha. No
   primeiro login, o perfil de **Administrador** é criado automaticamente.
4. Em **Configurações**, preencha os dados da clínica, envie logo e papel
   timbrado, carregue a tabela padrão de procedimentos e cadastre a equipe
   (dentistas e recepção) em **Equipe e acessos**.

> Enquanto `ADMIN_EMAIL` estiver com o valor de exemplo, a tela de login
> mostra estas instruções e ninguém entra como administrador.

## Firebase

- Projeto: **clinica-odontologica-42190** (plano Spark, gratuito)
- Firestore em `southamerica-east1` (São Paulo), modo de produção, regras:
  leitura/escrita somente para usuários autenticados.
- Authentication: e-mail/senha ativado.
- Coleções: `config` (dados da clínica, logo, timbrado, modelos),
  `users` (perfis da equipe), `patients`, `appointments`,
  `clinical_notes`, `odontogram`, `treatments`, `financial`, `inventory`,
  `stock_moves`, `lab_orders`, `documents`, `invoices`, `procedures`,
  `whatsapp_messages`.
- O sistema funciona offline (persistência local do Firestore) e sincroniza
  quando a internet volta.
- Logo e papel timbrado são guardados como imagem dentro das configurações
  (comprimidas no envio). Se a imagem for muito grande, o sistema avisa.

## Como publicar e atualizar

**GitHub Pages (recomendado para o teste da equipe):**

1. Crie um repositório no GitHub (pode ser público — o código não contém
   senhas; os dados ficam protegidos pelo login do Firebase).
2. Envie `index.html` (e este `README.md`) para a raiz do repositório.
3. Em **Settings → Pages**, escolha a branch `main`, pasta `/ (root)`.
4. O link gerado (`https://usuario.github.io/repositorio/`) é o endereço
   que a equipe vai usar.

**Atualizar:** substitua o `index.html` no repositório pela nova versão.
Os dados não são afetados — ficam no Firebase.

**Servidor próprio:** basta copiar o `index.html` para a pasta pública da
hospedagem (`public_html`, `www` ou `htdocs`). Não precisa instalar nada.

## Backup

Em **Configurações → Backup dos dados** (somente administrador):

- **Salvar arquivo de backup** baixa um JSON com **todos** os dados da
  clínica: pacientes, prontuários, agenda, financeiro, estoque,
  laboratório, documentos, notas, WhatsApp, equipe, configurações, logo e
  papel timbrado.
- **Subir um backup** mostra o resumo do arquivo (clínica, data e
  quantidades) e, após confirmação, restaura **substituindo** os dados
  atuais. Arquivo inválido é recusado sem alterar nada.

Faça backup com frequência (ex.: toda semana) e guarde o arquivo em local
seguro — ele contém dados de pacientes.

## Observações

- O sistema começa **vazio**, sem dados de exemplo.
- Nota fiscal: o RPS em XML é gerado aqui; a NFS-e definitiva exige
  certificado digital e integração com a prefeitura do município.
- WhatsApp: o envio assistido usa o WhatsApp da clínica. Para disparo
  automático, é preciso contratar a API oficial da Meta (coexistência no
  número atual ou número dedicado), aprovar os modelos de mensagem e
  preencher os campos em Configurações.
