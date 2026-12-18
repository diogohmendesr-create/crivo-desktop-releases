# Guia de instalação do Crivo Notarial Desktop no cartório

Para o escrevente e o Titular da serventia. Versão de referência: **Crivo
Notarial Desktop 0.1.71** (canal `desktop`). Tudo o que está aqui descreve o que
o aplicativo faz hoje — telas, mensagens e limites vêm do próprio produto
(ADR-0070/0071/0072 e `docs/desktop/gateway-local.md`).

## O que é (em uma frase)

O Crivo Notarial Desktop é o Crivo rodando **dentro do computador do cartório**:
os dados de trabalho (pessoas, imóveis, minutas, certidões em PDF) ficam no
próprio computador; a nuvem da Crivo serve só para login, licença e alguns
serviços sem dados pessoais. Cada computador tem a sua própria base — dois
computadores **não** compartilham dados entre si (isso é por desenho; o backup
e a restauração, abaixo, são o caminho para mover dados de uma máquina a outra).

## 1. Antes de instalar — checklist

- [ ] **Windows 10 ou 11 (64 bits)**. Não precisa de usuário administrador: a
      instalação é "por usuário" e os dados ficam na pasta do perfil Windows
      (`%LOCALAPPDATA%/CrivoDesktop`). Por isso, **instale e use sempre com o
      mesmo usuário Windows** — cada usuário Windows tem a sua própria base.
- [ ] **4 GB de memória** e **2 GB livres em disco** (o banco e os PDFs
      crescem com o uso).
- [ ] **Google Chrome instalado** no local padrão (`C:/Program Files/Google/Chrome`
      ou `C:/Program Files (x86)/...`). As certidões são emitidas com o Chrome
      de verdade do computador; sem ele a emissão falha com a mensagem
      "chrome.exe não encontrado — instale o Google Chrome no computador".
- [ ] **Internet** no computador. O login, a licença, a extração de documentos
      e a resolução de captcha passam pela nuvem; os portais de certidão são
      acessados diretamente pelo Chrome do cartório.
- [ ] **Conta Crivo já criada** para quem vai usar o computador (o convite de
      onboarding da Crivo cria a conta, a serventia e o período de teste). O
      Desktop não cria contas — ele faz login numa conta que já existe.
- [ ] **Titular com aplicativo autenticador no celular** (Google Authenticator,
      Microsoft Authenticator ou similar): a conta do Titular exige verificação
      em duas etapas (MFA). Se ainda não estiver ativada, o app pede para ativar
      no primeiro login.
- [ ] **Conta gov.br de nível prata ou ouro para cada escrevente que for emitir
      a Certidão Única de Débitos Sefaz/PGE-SP** (a certidão estadual de SP, que
      substituiu a CND da Sefaz desde 14/10/2026). O portal em que ela é emitida
      (SIDEB) só aceita login no gov.br. A conta é da pessoa, não do cartório: o
      Crivo **nunca vê nem guarda a senha, o segundo fator ou a sessão** do
      gov.br. O login é feito por você, numa janela do Google Chrome (seção 7,
      item 7). Quem tem conta de nível bronze precisa subir o nível no próprio
      gov.br antes.
- [ ] **Uma conta do Windows para cada escrevente**, se cada um for emitir a
      Certidão Única com o próprio gov.br. A sessão do gov.br fica guardada pelo
      Chrome na conta do Windows em uso: quem divide a mesma conta do Windows
      divide a mesma sessão, e a certidão sai com a sessão de quem entrou no
      gov.br, não de quem pediu. Lembre que cada conta do Windows tem a sua
      própria base do Crivo (primeiro item desta lista); o backup e a
      restauração (seção 6) são o caminho para mover dados de uma conta a outra.
- [ ] **Antivírus**: o app inicia dois programas auxiliares no próprio
      computador (`postgres.exe` e `postgrest.exe`). Eles **não abrem porta na
      rede** — só conversam dentro da máquina (porta local 54321). Se o
      antivírus do cartório bloquear programas desconhecidos, avise o
      responsável de TI antes (ver "Se algo falhar").

## 2. Baixar o instalador

**Pelo Crivo na internet** — entre em www.crivonotarial.com.br, vá em
**Configurações → aba "Crivo Desktop"** e clique em **"Baixar instalador"**
(o botão ao lado, "Guia de instalação", abre este guia). Dentro do Crivo
Desktop esses dois botões abrem o navegador padrão do Windows (a partir da
versão 0.1.18); o download cai na pasta Downloads.

**Ou pelo caminho direto** — abra este endereço no navegador e o download do
instalador da versão mais recente começa sozinho (o arquivo
`CrivoDesktop-windows-x64-setup.exe`, cerca de 170 MB, vai para a pasta
Downloads):

**https://github.com/diogohmendesr-create/crivo-desktop-releases/releases/latest/download/CrivoDesktop-windows-x64-setup.exe**

O instalador **não fica em nenhuma pasta** do computador nem na lista de
arquivos do GitHub — ele só existe como download pelo endereço acima (ou pela
página abaixo). Se você cair na página inicial do repositório (uma lista de
pastas e arquivos), procure **"Releases"** na coluna da direita.

Se preferir ver a página da versão (ou se o endereço acima não baixar nada):

1. Abra **https://github.com/diogohmendesr-create/crivo-desktop-releases/releases/latest**
   É uma página do GitHub (onde a Crivo publica as versões): no alto, o título
   com o nome do aplicativo e a versão mais recente, e um parágrafo curto. **O download
   fica na caixa "Assets"**, logo abaixo desse texto — se a caixa estiver
   recolhida, clique em "Assets" para abrir.
2. Na caixa "Assets" aparecem quatro itens. Clique só em
   **`CrivoDesktop-windows-x64-setup.exe`**.
   - `latest.json` é de uso interno do atualizador — ignore.
   - "Source code (zip)" e "Source code (tar.gz)" são o código-fonte, que o
     GitHub adiciona sozinho a toda versão — ignore.
   - Se algum dia aparecer um arquivo `.msi`, não use (é para instalação
     corporativa por TI e criaria uma segunda instalação paralela).

## 3. Instalar — e o aviso do SmartScreen

1. Dê dois cliques no `CrivoDesktop-windows-x64-setup.exe`.
2. O Windows vai mostrar uma tela azul **"O Windows protegeu o seu computador"**.
   Isso acontece porque o instalador **ainda não tem certificado de assinatura
   de código** (a Crivo emitirá quando o CNPJ estiver constituído). Não é
   detecção de vírus — é o Windows dizendo que não conhece o programa.
   - Clique em **"Mais informações"** e depois em **"Executar assim mesmo"**.
   - Se o botão "Executar assim mesmo" não aparecer, o SmartScreen do
     computador está em modo "bloquear"; o responsável de TI precisa liberar.
     **Não** use truques de "desbloquear arquivo" nem extrair com programas de
     compactação — o procedimento oficial é o botão acima.
3. O instalador roda sem pedir senha de administrador e cria "Crivo Notarial
   Desktop" no menu Iniciar.
4. **Instale somente o arquivo baixado pelos caminhos da seção 2** — nunca um
   instalador recebido por e-mail, WhatsApp ou pendrive, mesmo que pareça
   vir da Crivo. Enquanto não há certificado de assinatura, o que garante a
   origem é o endereço de download (e o código SHA-256 publicado na página
   da versão, que o TI pode conferir).

## 4. Primeira abertura

Ao abrir, aparece uma tela de preparação com as etapas:

- "Verificando ambiente…" → "Iniciando o serviço local…"
- "Verificando atualizações…" → tela de login.

Num computador comum isso leva **menos de 30 segundos** na primeira vez
(medido: 9 segundos, incluindo a montagem do banco do zero) e poucos segundos
nas aberturas seguintes. Se o computador for lento ou o antivírus estiver
inspecionando os programas novos, depois de 10 segundos aparece
**"Preparando o banco de dados local — a primeira execução pode levar alguns
minutos…"** — é normal; o limite é de 3 minutos antes de o app desistir com a
mensagem "não respondeu a tempo" (tabela abaixo).

Mensagens possíveis nessa tela e o que significam:

| Mensagem | O que fazer |
|---|---|
| "A porta 54321 está em uso por outro programa. Feche outros aplicativos Crivo (ou o Supabase CLI) e tente novamente." | Há outro Crivo Desktop aberto (talvez em outro usuário Windows) ou um programa técnico usando a mesma porta. Feche-o e clique em "Tentar novamente". |
| "Encerrando instância anterior…" | Ficou um serviço local de uma abertura anterior (o app foi fechado à força ou o computador desligou). Normal: o app o encerra e segue sozinho em poucos segundos. |
| "Aguardando a instância anterior finalizar um trabalho em curso…" | O app anterior ainda está terminando uma emissão. Espere; ele substitui sozinho. |
| "O serviço local não respondeu a tempo. Tente novamente ou contate o suporte." | Geralmente antivírus segurando o `postgres.exe` na primeira execução. Tente de novo. **Se repetir, e principalmente se o nome da conta do Windows tiver acento (José, Antônio):** baixe a versão mais recente e instale por cima, sem desinstalar e sem apagar `%LOCALAPPDATA%/CrivoDesktop`. Depois veja "Se algo falhar". |
| "Instalação incompleta — reinstale o Crivo Notarial Desktop." | Arquivos do instalador faltando. Baixe e instale novamente. |

**Fechar a janela não fecha o app.** O "X" da janela só a esconde: o Crivo
Desktop continua rodando na **bandeja do Windows** (ícone ao lado do relógio),
cuidando da fila, do backup automático e da verificação do TJ-SP. Para abrir a
janela de novo, clique no ícone da bandeja (ou no atalho do menu Iniciar). Para
encerrar de verdade: botão direito no ícone da bandeja → **"Sair"**.

## 5. Login

1. Informe o **e-mail e a senha da conta Crivo** e clique em **Entrar**.
   ("Verifique email e senha." = credenciais erradas.)
2. **Titular:** se a verificação em duas etapas ainda não estiver ativa, o app
   mostra **"Ativar MFA"** — leia o QR code com o aplicativo autenticador e
   digite o código. Nas próximas entradas, o código de 6 dígitos é pedido
   ("Verifique no seu aplicativo autenticador."), exceto em dispositivo já
   marcado como confiável.
3. O login precisa de internet. Depois de logado, o trabalho é feito
   localmente.

**Modo somente-leitura.** Se a assinatura/teste da serventia não estiver ativa,
ou se o computador ficar **mais de 7 dias sem conseguir falar com a nuvem**, o
app entra em somente-leitura e avisa: *"O Crivo Desktop está em modo
somente-leitura — gravar está desabilitado, mas exportar e baixar continuam
disponíveis."* Consultar, exportar e baixar **nunca** são bloqueados. Para
voltar ao normal: reconecte à internet e entre de novo (ou regularize a
assinatura).

## 6. Backup — obrigatório, e a senha é só sua (Titular)

O backup protege o cartório contra disco quebrado, computador roubado ou
formatação. **Ele é a única cópia dos dados fora deste computador: a nuvem da
Crivo não recebe os arquivos de backup.**

Onde: na barra lateral, seção **GOVERNANÇA → Configurações** (o mesmo item
existe no menu da conta, nas suas iniciais no rodapé da barra) → última aba,
**"Crivo Desktop"**. A tela que abre se chama **"Manutenção — Crivo Desktop"**. Só o Titular vê a configuração ("A
configuração de backup é uma ação exclusiva do Titular da serventia.").

1. **Pasta de backup neste computador**: uma pasta que já exista (o app **não
   cria** a pasta).
   Exemplos: `D:/Backups/Crivo` ou a pasta de rede no formato que a tela
   mostra no campo. O ideal é uma pasta
   **fora deste computador** (servidor da rede, HD externo, pasta sincronizada
   com uma nuvem de arquivos do cartório).
2. **Senha de backup** + **Confirmar senha**. Leia o aviso da tela — ele é
   literal:

   > **Guarde esta senha. Sem ela, NENHUM backup poderá ser restaurado — não há
   > recuperação.**

   A senha é **do Titular, guardada fora do app** (cofre de senhas do cartório,
   envelope lacrado — o que a serventia usar para segredos). **A Crivo não tem,
   não guarda e não consegue recuperar essa senha.** Perdeu a senha = os
   backups já feitos viram arquivos inúteis. Trocar a senha vale só para os
   backups seguintes.
3. **Backup automático diário**: vem **Desligado** — clique para deixar
   **Ligado**. Ele roda uma vez por dia, sem interromper o trabalho (o
   computador precisa estar ligado com o app rodando em algum momento do dia).
4. Clique em **"Salvar configuração"** (aparece "Configuração de backup
   salva") e depois em **"Fazer backup agora"**. Em poucos segundos a tela
   mostra "Backup concluído: …" e o arquivo aparece na lista **"Backups na
   pasta configurada"** e na pasta, com o nome
   `crivo-backup-<data>-<hora>-<id>.crivobak` (a hora do nome é a universal,
   3 horas à frente de Brasília; a coluna "Criado em" da lista mostra a hora
   local). O arquivo é cifrado; só abre com a senha. A coluna "Versão" é a
   versão interna do serviço local (ex.: 0.2.10 — acompanha a do Crivo Companion), não a do aplicativo.

O card **"Status desta instalação"** na mesma tela mostra "Banco local" e "API
local" (devem estar "Ativo"/"Ativa"), as migrações aplicadas, o dispatcher de
emissões, a sincronização com a nuvem e o último backup bem-sucedido.

A partir da **desktop-v0.1.59**, o próprio app lembra o Titular: quando nunca
houve backup concluído, quando o último tem 7 dias ou mais, ou quando a última
tentativa falhou, aparece um aviso no topo de todas as telas, com **"Fazer
backup agora"** (leva a esta tela, já na seção de backup) e **"Lembrar
amanhã"** (esconde o aviso por 24 horas). Só o Titular vê o aviso; ele não
substitui o backup automático — é o sinal de que ele não está acontecendo.

### Restaurar um backup (máquina nova ou disco trocado)

Na mesma tela, no fim, botão **"Restaurar um backup…"**. Abre um assistente
de 3 passos — **Escolher → Validar → Executar**:

1. **Escolher:** a lista mostra os backups da pasta configurada (arquivo, data,
   tamanho); marque o desejado ou informe o caminho completo de um arquivo
   vindo de outro computador. Digite a **senha de backup** → **Continuar**.
2. **Validar:** o app abre o arquivo **sem mexer em nada** ainda. Senha errada
   para aqui: *"Senha de backup incorreta. Use a senha definida quando o
   backup foi configurado — sem ela, o arquivo não pode ser aberto."* → Voltar
   e tentar de novo. Com a senha certa, mostra quando o backup foi criado e a
   versão, e avisa: *"Todos os dados atuais deste computador serão
   substituídos pelos do backup."* → **Continuar**.
3. **Executar:** digite **`RESTAURAR`** e clique em **"Restaurar agora"**. Em
   poucos segundos ("Validando o backup…" → "Restaurando banco…" →
   "Reiniciando…") aparece **"Restauração concluída"** → **"Recarregar
   agora"**. O app volta logado, com os dados do backup.

Os dados que estavam no computador **não são apagados**: ficam guardados em
`%LOCALAPPDATA%/CrivoDesktop/pgdata.pre-restore-<data-hora>` e
`storage.pre-restore-<data-hora>` por segurança (podem ser removidos depois,
quando tiver certeza de que a restauração está certa). O que uma restauração
interrompida ou que falhou deixou pela metade também fica, com o nome
`.restauracao-incompleta-<data-hora>`. São cópias completas dos dados do
cartório, **sem senha**, e não saem sozinhas: guarde-as só o tempo da
conferência. Num computador
recém-instalado é preciso **fazer login com internet uma vez** antes de
restaurar.

## 7. Primeiro teste — uma certidão avulsa

Objetivo: provar que fila, Chrome e nuvem estão funcionando antes de usar em
ato real.

1. Barra lateral **Certidões** → aba **Painel** (é a que abre; ao lado ficam
   as abas **Acervo** e **Alertas**) → botão **"Emitir avulsa"** (canto
   superior direito). Abre uma janela com o formulário: **Pessoa
   Física**, o **CPF** e a lista **"Tipos de certidão"** (marque só o que for
   testar). Conforme o tipo, aparecem campos extras: Receita Federal pede a
   **data de nascimento**; TJ-SP pede **nome completo**, **RG** (opcional) e
   **gênero**. O botão **"Emitir certidões selecionadas"** só habilita com
   tudo preenchido.
2. Use o **seu próprio CPF** (de quem está fazendo o teste) — os portais
   conferem o CPF na Receita; CPF inventado falha. Não use o CPF de outra
   pessoa sem autorização dela por escrito, guardada pelo cartório: a
   certidão emitida é real, fica no computador e entra nos backups. Ao
   terminar o teste, faça um backup novo (as certidões de teste ficam na aba
   **Acervo** de Certidões como qualquer outra).
3. Depois de "Emitir", a janela fecha, aparece "1 certidão(ões)
   enfileirada(s)" e a certidão entra no painel agrupada pelo CPF. O status
   passa por **"Aguardando Companion"** (na fila — o nome é herdado de outro
   produto da Crivo; aqui significa só "na fila") → **"Processando"** →
   **"Emitida"**, com o botão **"Baixar PDF"**. O PDF é salvo na pasta
   **Downloads** do Windows e abre sozinho no leitor de PDF do computador — o
   mesmo vale para "Baixar" nas abas Acervo e Alertas e para o PDF e o Word
   exportados da minuta. O **"Baixar lote (.zip)"** abre a pasta Downloads com
   o arquivo marcado. Para guardar o arquivo em outro lugar, use **"Salvar
   como"** no programa que abriu. Se o Word mostrar a faixa de **Modo de
   Exibição Protegido**, confira que é o arquivo que você acabou de exportar
   antes de habilitar a edição.
4. **Primeiro teste: CNDT (PF).** Não usa o Chrome (é direto com o TST) —
   cerca de **15 segundos**.
5. **Segundo teste: Receita Federal (PF).** O app usa o **Google Chrome em
   segundo plano** para preencher o portal — cerca de **1 minuto e meio**.
   A partir da versão 0.1.17, nenhuma janela fica na tela (no máximo uma piscada
   rápida no começo; nas versões anteriores a janela do Chrome aparece): pode
   continuar trabalhando normalmente e acompanhe pelo status na tela do Crivo.
   Em alguns computadores — quando o antivírus ou uma política da rede bloqueia
   o recurso de ocultar — a janela do Chrome **aparece, como sempre apareceu**:
   nesse caso não feche nem mexa nela; a emissão funciona do mesmo jeito. Se a
   pessoa já tiver uma certidão da Receita ainda válida, o portal devolve
   essa mesma certidão (com a data de emissão original) — é o comportamento
   da Receita, não um erro.
6. **TJ-SP (Justiça Estadual) é diferente:** o app faz o pedido no e-SAJ em
   segundo plano (cerca de 1 minuto) e a certidão fica como **"Aguardando e-SAJ"**;
   o tribunal gera o documento depois de um tempo e o app volta lá sozinho
   para buscar o PDF — a cada 6 horas enquanto estiver rodando (e ao abrir,
   se já passaram 6 horas desde a última verificação). Em geral o pedido fica
   pronto em minutos, mas o prazo oficial é de dias — não é erro. Computador
   desligado não verifica: o app precisa estar rodando (a janela pode estar
   fechada — basta o ícone na bandeja).
7. **Certidão Única Sefaz/PGE-SP: "Entrar no gov.br".** A certidão estadual de
   SP (na lista "Tipos de certidão", "Certidão Única de Débitos Sefaz/PGE-SP
   (PF)" e "(PJ)", que só pedem o CPF ou o CNPJ) é emitida no portal SIDEB com
   o login do gov.br de quem pede. Por isso o Crivo precisa que você entre no
   gov.br neste computador. A sessão fica guardada pelo Chrome enquanto o gov.br
   a mantiver; ela expira sozinha depois de um tempo sem uso. Entre no gov.br
   no início do expediente e depois de pausas longas; o Painel avisa quando for
   preciso. O login é seu: o Crivo não vê a senha nem o segundo fator, e guarda
   só o que o próprio Chrome guarda.
   - Peça a certidão pelo formulário avulso ou pelo checklist da minuta. Sem
     sessão no gov.br, ela espera na fila (**"Aguardando login no gov.br"**) e
     no topo do Painel de Certidões aparece o aviso
     **"Para emitir a Certidão Única Sefaz/PGE-SP, entre no gov.br neste
     computador."**
   - Clique em **"Entrar no gov.br"**. O Crivo mostra um aviso com o que vai
     acontecer (a janela do Chrome, o que fica guardado, por quanto tempo e como
     sair) e só abre a janela depois que você clicar em **"Abrir o Chrome"**. O
     aviso aparece toda vez, de propósito.
   - Abre uma janela do Google Chrome no portal SIDEB. Entre com a sua conta
     gov.br (nível prata ou ouro), com o segundo fator, como faria no portal. O
     Painel mostra "Janela do Chrome aberta. Entre no gov.br e volte aqui; a
     fila retoma sozinha."
   - Quando o SIDEB mostrar a tela de emissão, o Crivo percebe, **fecha a janela
     sozinho** e avisa "Sessão gov.br ativa. As certidões na fila serão
     emitidas." As certidões que esperavam saem sem outro clique. Se a janela
     for fechada antes do fim do login, ou se passarem 10 minutos, o aviso volta
     ao Painel e basta clicar em "Entrar no gov.br" de novo; nada se perde.
   - Com a sessão ativa, as próximas Certidões Únicas saem sem login, em
     segundo plano. Depois de uma pausa longa a sessão expira sozinha e o aviso
     volta ao Painel: basta entrar no gov.br de novo. Enquanto está ativa, o
     Painel mostra a linha "gov.br: sessão ativa neste computador", com o
     horário do login.
   - A certidão da Pessoa Jurídica sai pelos 8 primeiros dígitos do CNPJ (a
     raiz, como o portal exige) e vale para a matriz e todas as filiais. A
     validade é de 90 dias. Se o SIDEB informar pendências para o CPF ou o CNPJ,
     ele não emite certidão: o painel mostra o motivo em português, e é preciso
     consultar o portal para regularizar.
   - **Para sair** (antes de deixar o cartório ou de ceder o computador), use
     **"Sair do gov.br e remover o perfil"**. No Painel de Certidões o botão
     está tanto na linha "gov.br: sessão ativa neste computador" quanto no
     aviso "entre no gov.br" (sempre que o perfil existir no computador), e o
     Titular também pode remover em Configurações → aba Crivo Desktop → "Sessão
     gov.br (SIDEB)". Veja "Quando um escrevente deixa o cartório", mais abaixo.

Se uma emissão falhar, o painel mostra o motivo em português. Falhas
temporárias (portal fora do ar, instabilidade) são tentadas de novo sozinhas;
falhas definitivas (dado inválido, portal recusou) pedem correção do dado e
nova emissão.

## 8. Minuta de escritura com IA (opcional — Titular)

O módulo de escritura (a aba **Escritura** nas minutas com tipo de ato
"Escritura") e a IA que ajuda a redigir e conferir o texto são **configurações
deste computador**, não da conta na nuvem. Ligar o módulo no site da Crivo
**não** liga no Desktop, nem o contrário — a sincronização com a nuvem copia
só o nome e o CNPJ da serventia. Cada computador do cartório é configurado
separadamente, nos dois passos abaixo.

1. **Ligar o módulo (Titular).** Barra lateral **GOVERNANÇA → Configurações**,
   aba **"Geral"**, card **"Minuta de escritura (opcional)"** → botão
   **"Ativar módulo Escritura"** (o botão passa a "Ativado — desativar").
   Vale para todos os usuários deste computador. Sem isso a aba Escritura não
   aparece e os botões de IA respondem que o módulo está desativado.
2. **Conectar a conta OpenAI (Titular, um vínculo por computador).** Mesma
   tela de Configurações, última aba **"Crivo Desktop"** (a tela "Manutenção —
   Crivo Desktop"), card **"Conta OpenAI (IA local)"** → **"Conectar conta
   OpenAI"**. Aparece um código; clique em **"Abrir página de ativação"**,
   entre com a assinatura ChatGPT **do cartório** e digite o código. O estado
   passa de "Aguardando ativação" para **"Conta conectada"** sozinho.
   - O vínculo fica **neste computador, na conta do Windows em uso**,
     protegido pelo Windows. **Não entra no backup e não vai para a nuvem** —
     computador novo, disco restaurado ou outra conta do Windows = conectar de
     novo (é só repetir este passo).
   - **"Desconectar"** apaga o vínculo deste computador; a assinatura ChatGPT
     do cartório não é alterada.

**O que a IA faz no Desktop.** Na aba Escritura, cada seção tem **"Ajustar com
IA"** (reescreve o trecho conforme a instrução do escrevente) e **"Conferir com
IA"** (aponta exigências e alertas citando as normas do Crivo). O texto da
seção vai para a OpenAI **pela conta do cartório**, nunca para a Crivo. Sem
conta conectada, esses dois botões avisam que não há provedor de IA e mostram
o botão **"Conectar conta OpenAI"**, que leva direto à aba "Crivo Desktop" do
passo 2; o resto do módulo (gerar a minuta, lacunas `[[FALTA]]`, modelos,
exportação) funciona normalmente sem IA.

## 8.1 Conector e plugin no aplicativo do Claude (opcional — Titular)

Se o cartório usa o **aplicativo do Claude** (da Anthropic) para redigir, dá
para ligá-lo ao Crivo Desktop: o Claude passa a consultar as qualificações e
as certidões, a emitir só as que faltam e a trabalhar na **pasta da
escritura**, a pasta do computador com os documentos do ato: envia os
documentos para a leitura do Crivo, organiza os nomes dos arquivos, salva na
pasta os PDFs das certidões e grava um rascunho da escritura em Word. O
conector só fala com o Crivo Desktop desta máquina. Os documentos enviados para a leitura seguem o mesmo caminho de
quando são enviados pela tela do Crivo, e a leitura **consome créditos do
cartório**, como pela tela; cada emissão também consome. A conferência da
leitura, as pendências e as decisões continuam na tela do Crivo Desktop. O que
o Claude recebe do Crivo vai para a Anthropic pela conta Claude do cartório
(ver os Termos de Uso, seção 4-B, em www.crivonotarial.com.br/termos), e os
documentos da pasta que o próprio Claude abrir também: isso é uso do Claude
pelo cartório, com a conta do cartório, fora do Crivo. O passo a passo para o
dia a dia está no manual do app, capítulo "Conector para o Claude (Desktop e
Code)", no item "Ajuda".

São **duas peças**: o **conector**, uma extensão (`.mcpb`) que dá ao Claude as
15 ferramentas do Crivo, e o **plugin** `crivo`, um `.zip` com os quatro roteiros
da pasta da escritura. Passos do aplicativo do Claude para Windows
**5.1231.2** (de 10/11/2026); a instalação do conector e do plugin foi conferida de novo na **5.11492.2**, em 13/11/2026. O aplicativo tem duas áreas, **Claude** e **Code**, escolhidas no menu "Ir"; este guia usa a
área Claude, que é a do dia a dia. Se a sua versão mostrar outro nome de menu,
procure a opção equivalente. A pasta da escritura exige o Crivo Desktop
**0.1.60** ou mais novo; antes dela, o conector só consulta e emite (a partir
da 0.1.55; nas versões 0.1.47 a 0.1.54 o conector não existia — atualize o
app). O rascunho da escritura em Word, com o quarto roteiro, exige a **0.1.62**
ou mais nova.

1. **Remova a extensão antiga.** Se o Claude tem a extensão **"Crivo
   Certidões"**, desinstale-a pelo menu dela, em **Configurações →
   Extensões**. Com ela ao lado da nova, o Claude chama as duas e se confunde.
2. No Crivo Desktop, abra **Configurações → aba "Crivo Desktop" (tela
   Manutenção) → "Conector para o Claude (Desktop e Code)"**, bloco
   **"Instalar em três passos"**. Se o aplicativo do Claude ainda não está
   nesta máquina, o passo 1 da tela, **"Baixar o Claude"**, abre o site
   oficial.
3. **Chave (passo 2 da tela).** Clique em **"Gerar chave de pareamento"** (ou
   **"Gerar nova chave"**, se já estiver pareado) e em **"Copiar chave"**. Ela
   aparece uma única vez — se perder, gere outra. A chave é **uma só** para a
   extensão e o terminal (seção 8.2): gerar outra desliga a anterior nos dois.
   Se o cartório pareou antes da versão 0.1.47, gere uma chave nova: as
   versões 0.1.47 a 0.1.54 apagaram o pareamento ao abrir.
4. **Conector (passo 3 da tela).** Clique em **"Baixar conector (.mcpb)"**. O
   navegador padrão do Windows abre e o arquivo
   `CrivoDesktop-claude-connector.mcpb` vai para a pasta Downloads. No Claude:
   **Configurações → Extensões → "Configurações avançadas"** → **"Instalar
   extensão"** → escolha o arquivo (a tela de Extensões também aceita arrastar
   o arquivo para ela). Confira o nome **"Crivo Notarial Desktop"** e clique em
   **"Instalar"**; se o conector já estava instalado, o botão se chama
   **"Atualizar"**, e a extensão continua ligada, com a chave. Cole a chave no campo **"Chave de pareamento do Crivo
   Desktop"** e salve. A extensão é instalada **desligada**: ligue-a na tela
   dela.
5. **Plugin (passo 3 da tela).** Clique em **"Baixar plugin (.zip)"**; o
   arquivo `CrivoDesktop-claude-plugin.zip` vai para a pasta Downloads. Não
   descompacte. No Claude: página **"Plugins"** → **"Adicionar"** → **"Fazer
   upload de plugin"** → escolha o arquivo. A tela de envio mostra o nome e a
   descrição do plugin e avisa "Só faça upload de plugins em que você confia,
   porque a Anthropic não controla o que eles fazem."; confirme. O plugin
   aparece em **"Seus plugins"** como **"Crivo"**, "Por você", com os quatro
   roteiros (`abrir-escritura`, `organizar-pasta`, `certidoes-da-escritura` e
   `rascunhar-escritura`), a nota "Este plugin não inclui nenhum conector" e o selo "Apenas adiciona
   instruções para o Claude". O conector aparece na mesma página como
   extensão para desktop: são as duas peças. Um envio do plugin vale para as
   duas áreas do aplicativo e carrega numa conversa nova, sem reiniciar.
6. **Permissões das 15 ferramentas.** Na área Claude, com a conversa no modo
   de permissão **"Manual"**, o Claude pede aprovação num cartão antes de cada
   ferramenta, com **"Recusar"**, **"Sempre permitir"** e **"Permitir uma
   vez"**. O cartão mostra o nome técnico da ferramenta (a busca de pessoa
   apareceu como "Search subject"). **O cartão só aparece no modo "Manual".**
   O seletor **"Modo de permissão"** fica logo abaixo da caixa de mensagem, ao
   lado do nome do modelo, com **"Manual"** e **"Auto"**, e o aplicativo
   passou a abrir as conversas em **"Auto"** (conferido na versão 5.11492.5).
   Nesse modo, segundo a própria tela de permissões do Claude, uma
   verificação automática barra o que julgar arriscado, mas no resto o
   Claude pode agir sem perguntar, mesmo nas ferramentas em **"Requer
   aprovação"**. Em toda conversa com o Crivo, escolha **"Manual"** antes do
   primeiro pedido. Os roteiros continuam pedindo o *sim* no chat antes de
   gravar; o cartão é a segunda confirmação, e ela só existe no "Manual".
   - **Consultas (10) — podem ficar em "Sempre permitir"**, para não confirmar
     cada uma: `crivo_status` (estado do Crivo Desktop), `search_subject`
     (buscar pessoa), `get_subject` (qualificação completa), `list_minutas`,
     `get_minuta` (detalhe de uma minuta), `list_certidoes`, `read_certidao`
     (ler uma certidão), `get_emission_status` (acompanhar emissões),
     `open_folder` (abrir a pasta da escritura, sem enviar nada) e
     `get_reading_status` (acompanhar a leitura).
   - **Gravação (5) — sempre "Permitir uma vez", nunca "Sempre permitir":**
     `create_minuta_from_folder` (envia a pasta para a leitura; consome
     créditos), `emit_certidoes` (emite certidões; consome créditos),
     `rename_files` (renomeia documentos da pasta), `save_certidao_pdf`
     (salva PDFs na subpasta `Certidões`) e `write_docx` (grava o rascunho
     da escritura em Word na subpasta `Crivo`). Assim cada envio, cada
     emissão e cada mudança na pasta do cartório passam pelo seu OK. Se uma delas ficou
     liberada por engano, volte-a para **"Requer aprovação"** no Claude:
     **"Configurações"** → **"Extensões"** → **"Configurar"**, na linha do
     Crivo, e a lista **"Permissões de ferramentas"**. Se não achar onde mudar, clique em **"Revogar"** na Manutenção
     do Crivo Desktop: o Claude para de alcançar o Crivo (e, com isso, de
     renomear, de salvar e de gravar rascunho na pasta) até você gerar uma chave nova e colá-la na
     extensão. **Atenção:** "Revogar" só corta a
     conexão e não desfaz o "Sempre permitir" que ficou marcado no Claude.
     Depois de colar a chave nova, confira se a ferramenta voltou a pedir
     aprovação antes de usá-la; se não voltou e você não achar onde mudar, não
     a use e fale com o suporte.
7. **Teste da conexão.** Abra uma conversa nova na área Claude e peça:
   *"verifique a conexão com o Crivo"*. No cartão dessa consulta, "Sempre
   permitir" serve. A resposta deve mostrar `pareamento: paired`, a sessão
   `ok` e a versão do conector igual à do Crivo Desktop.
8. **Teste da pasta.** Crie uma pasta de exemplo (uma subpasta de Documentos
   serve) com um ou dois PDFs de uma escritura em preparação e abra uma
   conversa nova na área Claude. Escolha a pasta no seletor **"Projeto ou
   pasta"** (ou cole o caminho no pedido: no Explorador de Arquivos, clique
   com o botão direito na pasta, no Windows 10 segurando Shift, e escolha
   "Copiar como caminho") e peça: *"abra a escritura desta
   pasta no Crivo"*. O Claude usa o roteiro `abrir-escritura`: confere se o
   plugin e o conector são da mesma versão, lista a pasta, pergunta se a
   minuta já foi criada pela tela do Crivo e, antes de enviar, mostra a lista
   e avisa que a leitura consome créditos. Para testar sem gastar, responda
   "não" nesse ponto. Para testar a leitura, aprove o envio no cartão de
   `create_minuta_from_folder` (consome créditos, como pela tela) e, no fim,
   confira a minuta no Crivo Desktop. Se aparecer o cartão "Claude quer usar
   uma pasta no seu computador", com "Recusar" e "Permitir nesta sessão",
   saiba que ele é a permissão do próprio Claude ler os arquivos (o que ele lê
   assim vai para a Anthropic pela conta do cartório); as ferramentas do Crivo
   leem a pasta pelo conector e não dependem dele.

**O que o conector grava na pasta da escritura.** Só três subpastas: `.crivo`,
com o controle do Crivo (a minuta a que a pasta está ligada e o que já foi
enviado; não apague, salvo para recomeçar a pasta, como o manual explica);
`Certidões`, com os PDFs salvos; e `Crivo` (sem o ponto no começo), com os
rascunhos da escritura em Word e os modelos que o cartório deixar ali. Fora
delas, só muda o nome dos arquivos que o Titular aprovar, e nunca apaga nem sobrescreve arquivo do cartório. Aceita a
pasta deste computador ou de uma unidade de rede mapeada por letra (como Z:);
caminho de rede que começa com duas barras é recusado. Renomear não funciona
em pendrive ou cartão de memória (formatos FAT e exFAT).

**Rascunho da escritura em Word (a partir da 0.1.62).** O roteiro
`rascunhar-escritura` grava na subpasta `Crivo` um arquivo
`RASCUNHO - <nome da minuta> - <data>.docx`, que abre com um aviso de que é
rascunho e deixa como `[[FALTA]]`, realçado em amarelo, o que os documentos e o
usuário não informaram. Nunca sobrescreve (um nome já ocupado ganha ` (2)` a
` (9)`), não consome créditos e só grava depois do "sim" do usuário. Estado
civil, regime de bens e meação só vêm do PDF da qualificação que a tela da
minuta exporta ("Exportar PDF") e que o usuário anexa à conversa; sem ele, ficam
como `[[FALTA]]`. Para o rascunho sair com a página, as margens, o cabeçalho, o
rodapé e os estilos do cartório, deixe na subpasta `Crivo` um arquivo `.docx` do
cartório cujo nome não comece por RASCUNHO; o texto do corpo do modelo não entra
no rascunho, mas o resto do arquivo do modelo (propriedades do documento,
comentários e notas) continua dentro do rascunho: use um documento só com o
timbrado, não uma escritura antiga. O conector recusa o modelo, sem gravar nada,
em quatro casos: o arquivo não é um `.docx` válido; é grande demais; tem macros;
ou tem conteúdo que o Word atualiza ou busca sozinho (um campo que não seja
número de página, data, propriedades do documento ou referência cruzada, mala
direta, objeto embutido ou ligação com algo fora do arquivo, o que inclui o
documento ainda ligado a um modelo próprio do Office, o `.dotx`). Em qualquer um
deles o Claude oferece gravar sem modelo. O detalhe e o que fazer em cada caso
estão no manual do app, capítulo "Conector para o Claude (Desktop e Code)",
seção "O modelo do cartório para o rascunho".

**A sessão precisa estar ativa.** A chave só funciona neste computador, com o
Crivo Desktop **aberto e logado com a conta do Titular** que a gerou. Por
segurança, o Crivo Desktop encerra a sessão depois de **8 horas sem ninguém
mexer nele** (as chamadas do Claude não contam como uso): na manhã seguinte,
ou depois de um fim de semana, o Claude responde "Abra o Crivo Desktop e entre
com a conta que criou o pareamento" — basta entrar de novo no Crivo Desktop e
repetir o pedido. Quedas curtas de internet não derrubam a sessão.

**Atualizar ou desfazer.** Quando o Crivo Desktop atualizar (seção 9), baixe de
novo o conector e o plugin pela tela de Manutenção (os links são da versão em
uso) e instale os dois: o conector por cima, pelo mesmo caminho do passo 4 (se
o Claude pedir a chave de novo, cole-a ou gere outra), e o plugin apagando o
antigo e enviando o novo, como no passo 5. Se só uma das duas peças for
atualizada, os roteiros avisam "O plugin do Crivo e o conector estão em
versões diferentes." Confira as permissões do passo 6 depois, porque o Claude
pode voltar a pedir autorização. Para desfazer a integração, clique em
**"Revogar"** na tela do Crivo Desktop (o Claude passa a receber "não
pareado"). Para tirar o plugin: página **"Plugins"**, menu da linha do
"Crivo" → **"Apagar"**; o aplicativo pede confirmação ("Essa ação não pode ser
desfeita") e responde "Plugin removido". **"Desativar"**, no mesmo menu, só
desliga. Para tirar o conector, desinstale a extensão "Crivo Notarial Desktop"
pelo menu dela, na tela de Extensões. Nada disso mexe nas pastas das
escrituras: as subpastas `.crivo`, `Certidões` e `Crivo` ficam como estão.

## 8.2 Conector para o Claude Code (terminal) — opcional, Titular

O **Claude Code** é o Claude que trabalha no terminal do Windows. O mesmo
conector funciona nele, pelo programa `crivo-mcp.exe`, que vem junto com o
Crivo Desktop a partir da versão 0.1.59 (as ferramentas da pasta da escritura,
a partir da 0.1.60; o rascunho em Word, a partir da 0.1.62). Vale tudo o que a seção 8.1 diz sobre a conta Claude do
cartório, a sessão de 8 horas e os créditos. Antes de começar, o Claude Code
precisa estar instalado neste computador (o comando `claude` responde no
terminal).

**Quem usa o aplicativo do Claude com a extensão (seção 8.1) não precisa deste
registro.** Com os dois, a área Code do aplicativo sobe o conector duas vezes e
mostra as ferramentas do Crivo **em dobro**. Faça este registro só se o
cartório usa o Claude Code no terminal.

1. No Crivo Desktop, **Configurações → aba "Crivo Desktop" (tela Manutenção) →
   "Conector para o Claude (Desktop e Code)"**. O bloco **"Claude Code
   (terminal)"** mostra os dois
   comandos deste passo a passo, já com o caminho do programa, e um botão
   **"Copiar"** ao lado de cada um. (Se o bloco não aparecer, atualize o Crivo
   Desktop.)
2. Clique em **"Gerar chave de pareamento"** e copie a chave. A chave é **uma
   só para a extensão do aplicativo do Claude e o Claude Code**: se a extensão
   já está pareada e você ainda tem a chave, use a mesma; se gerar outra, a
   anterior para de funcionar nos dois, e a chave nova também tem de ser
   colada na extensão (seção 8.1, passo 4).
3. Abra o **Terminal** do Windows (no Windows 11 ele abre no PowerShell), cole
   o primeiro comando (o que começa com `&` e termina em `pair`, no formato
   `& "<caminho do crivo-mcp.exe>" pair`, com o caminho completo que a tela
   mostra) e tecle Enter. O `&` do início é o que faz o
   PowerShell rodar o programa: sem ele aparece o erro "Token 'pair'
   inesperado". No Prompt de Comando (cmd.exe), use o mesmo comando sem o `&`.
   Quando ele pedir, cole a chave e tecle Enter — a chave **não aparece na
   tela** enquanto você cola, de propósito. A resposta deve ser "Pareado com …"
   e o nome do cartório.
4. Cole o segundo comando (o que termina em `install claude-code`) e tecle
   Enter. A resposta deve ser "Conector registrado no Claude Code". Se o
   conector já estava registrado, a resposta é "O conector já está registrado
   no Claude Code (escopo user). Nada a fazer." — não há conflito nem nada a
   remover; a linha seguinte, que fala em `claude mcp remove`, só vale se o
   Crivo Desktop tiver mudado de pasta. (Na 0.1.59 a resposta era "O Claude
   Code não registrou o conector": também não há nada a remover.) Se o
   programa disser que não encontrou
   o Claude Code, ele mostra um comando que começa com `claude mcp add`: copie
   e rode esse comando no terminal em que o Claude Code funciona.
5. Feche e abra o Claude Code de novo e peça: *"verifique a conexão com o
   Crivo"*. A resposta deve mostrar a sessão `ok`. Depois de um `pair` novo,
   uma sessão do Claude Code que já estava aberta continua com a chave antiga:
   reconecte o conector com `/mcp` ou abra outra sessão.

**Roteiros no terminal.** O plugin da seção 8.1 não é instalado no terminal:
os quatro roteiros da pasta da escritura chegam como modelos de pedido do
próprio conector, com o mesmo texto (os comandos `/mcp__crivo__abrir_escritura`,
`/mcp__crivo__organizar_pasta`, `/mcp__crivo__certidoes_da_escritura` e
`/mcp__crivo__rascunhar_escritura`).

**Créditos e pasta do cartório.** O Claude Code pergunta antes de usar cada
ferramenta. Para as cinco que gravam — `create_minuta_from_folder` (a leitura
consome créditos), `emit_certidoes` (cada emissão consome créditos),
`rename_files`, `save_certidao_pdf` e `write_docx` (mexem na pasta do
cartório) —
**nunca** escolha a opção que libera para sempre: aprovar uma a uma é o que
garante que nenhum crédito sai e nenhum arquivo muda sem você ver. Na área
Code do aplicativo, o modo "Automático" decide sozinho e não pergunta: use o
modo que pede permissão.

**Onde fica a chave.** O `pair` guarda a chave num arquivo do seu usuário do
Windows (`%LOCALAPPDATA%/CrivoCompanion/mcp-cli/pairing-key.json`). Ela não
entra na configuração do Claude Code nem aparece em nenhuma tela do terminal.
O arquivo não é cifrado: quem usa esta mesma conta do Windows, ou um
administrador da máquina, consegue lê-lo. Sozinha a chave não serve — ela só
funciona com o Crivo Desktop aberto e logado neste computador — e é revogada a
qualquer momento em **"Revogar"**, na Manutenção.

**Conferir ou desfazer.** O comando de status (o mesmo do passo 3, trocando
`pair` por `status`) mostra se o Crivo Desktop está aberto e
se a chave foi aceita. Para desfazer, use **"Revogar"** na tela do Crivo
Desktop (vale para a extensão e o Claude Code); para apagar a chave
deste computador, o mesmo comando trocando `pair` por `unpair`; para tirar o
conector do Claude Code, `claude mcp remove crivo --scope user`.

## 9. Atualizações

O Desktop **nunca instala uma atualização sem perguntar**. Quando houver
versão nova, um aviso amarelo aparece no topo do app com o botão **"Reiniciar
e atualizar"**. Ao clicar, o app confirma que vai reiniciar (trabalhos em
andamento — emissões, backup — terminam antes; salve o que estiver
editando), fecha e reabre sozinho, e aí pergunta se pode instalar. Se não
houver backup nas últimas 24 horas, a pergunta é: *"Não há backup recente.
Recomendamos fazer um backup pela tela Manutenção antes de atualizar. Instalar
mesmo assim?"* — a recomendação é responder **Não**, fazer o backup pela tela
Manutenção e só então atualizar (o aviso continua lá; basta clicar de novo).
Durante a atualização o app fecha e reabre; se der erro, ele mostra "Tentar
novamente" sem perder os dados. Sair e abrir o app à mão continua
funcionando: a pergunta aparece na abertura — mas **sair é pelo ícone da
bandeja (botão direito → Sair)**; o X da janela só a esconde, e reabrir pela
bandeja volta à mesma sessão, sem passar pela verificação de versão.

Com o app aberto, ele confere sozinho se há versão nova a cada hora. Para
conferir na hora, o Titular abre **Configurações → aba Crivo Desktop**
(tela Manutenção) e, no
quadro **"Atualização do aplicativo"**, clica em **"Procurar
atualização"**: o quadro mostra a versão instalada e, se houver versão
nova, o mesmo botão **"Reiniciar e atualizar"** do aviso amarelo. Procurar
não instala nada; a instalação continua pedindo confirmação na abertura.

## 10. Se algo falhar

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Tela azul do Windows no instalador | SmartScreen sem certificado | "Mais informações" → "Executar assim mesmo" (seção 3). |
| Primeira abertura fica em "Preparando o banco de dados local…" e termina em "não respondeu a tempo" | Antivírus bloqueando `postgres.exe` ou a pasta `%LOCALAPPDATA%/CrivoDesktop` — **ou nome de conta do Windows com acento** (José, Antônio), corrigido a partir da versão 0.1.9 | TI adiciona exceção para a pasta do programa e para `%LOCALAPPDATA%/CrivoDesktop`; abra o app de novo. Se o nome da conta tem acento, **baixe a versão mais recente e instale por cima** — a atualização automática não alcança quem nunca conseguiu abrir o app. |
| "Um arquivo do Crivo Notarial Desktop está faltando ou foi bloqueado neste computador" — ou, até a versão 0.1.53, "O serviço local encerrou inesperadamente (código 2)" já na primeira abertura | Falta uma biblioteca do banco local: o antivírus removeu ou bloqueou um arquivo do programa, ou (até a 0.1.53) o computador não tinha o Microsoft Visual C++ Redistributable, que o instalador passou a trazer junto a partir da 0.1.54 | **Baixe a versão mais recente e instale por cima**, sem desinstalar e sem apagar `%LOCALAPPDATA%/CrivoDesktop`. Se o antivírus bloquear de novo, a TI adiciona exceção para a pasta do programa. |
| "A porta 54321 está em uso por outro programa" | Outro Crivo Desktop aberto (outro usuário Windows) ou programa técnico na porta | Feche o outro programa; "Tentar novamente". |
| O app foi fechado à força / o computador desligou no meio | — | Basta abrir de novo: o app substitui sozinho o serviço que ficou para trás. |
| Aviso "A restauração do backup foi interrompida" no topo da tela | O app foi fechado ou o computador desligou no meio de uma restauração. O Crivo voltou sozinho aos dados que estavam no computador antes dela (num computador novo, ele fica vazio) | O arquivo do backup não mudou. Comece a restauração de novo e deixe o app aberto até "Restauração concluída". |
| "Uma restauração de backup foi interrompida, e o Crivo não conseguiu voltar sozinho aos dados de antes dela." na abertura (até a versão 0.1.69, "O serviço local encerrou inesperadamente") | Um programa (em geral o antivírus) ou um processo do próprio Crivo que ficou travado segura a pasta dos dados, ou algo nela foi mexido à mão. O app para em vez de abrir um banco vazio; nada foi apagado | "Tentar novamente". Se continuar, reinicie o computador, que costuma resolver, e abra o app de novo. Se ainda aparecer, **não reinstale e não apague nada** em `%LOCALAPPDATA%/CrivoDesktop`: chame o suporte. Os dados estão em `pgdata.pre-restore-<data>` (e `storage.pre-restore-<data>`). |
| "O banco de dados do Crivo não está no lugar neste computador, e o Crivo parou para não abrir um banco vazio." na abertura | A pasta `pgdata` sumiu ou está incompleta (antivírus, limpeza de disco, pasta movida à mão), e há ao lado uma cópia de antes de uma restauração. Essa cópia pode ser antiga | "Tentar novamente". Se continuar, **não reinstale, não apague e não renomeie nada** em `%LOCALAPPDATA%/CrivoDesktop`: chame o suporte. A TI confere a quarentena do antivírus. |
| "Este Crivo Desktop está vinculado a outra serventia." ao entrar | Este computador já foi usado por uma conta de OUTRO cartório: o Desktop guarda os dados de um cartório só e recusa contas de outros | Entre com uma conta do cartório vinculado. Se o computador mudou de cartório de verdade, chame o suporte — a desvinculação apaga `%LOCALAPPDATA%/CrivoDesktop/org-binding.json` (e o banco local, que é do cartório anterior). |
| "chrome.exe não encontrado — instale o Google Chrome no computador" | Chrome ausente (a partir da versão 0.1.11 o Desktop encontra o Chrome instalado por máquina em `Program Files` E o instalado só para o usuário, em `%LOCALAPPDATA%`) | Instale o Google Chrome; qualquer uma das duas formas de instalação serve. |
| A janela do Google Chrome **aparece na tela** durante a emissão | O app oculta essa janela, mas só quando o computador deixa: antivírus ou política da rede bloqueando o PowerShell impedem, e o app então abre a janela como sempre abriu — a emissão não é afetada | Não feche nem mexa na janela. Se quiser a janela oculta, a TI libera o `powershell.exe` para o Crivo; o app confere de novo sozinho em até 7 dias (o suporte pode antecipar). |
| "Aguardando login no gov.br" na certidão, ou o aviso "Para emitir a Certidão Única Sefaz/PGE-SP, entre no gov.br neste computador." no topo do Painel | Não há sessão do gov.br neste computador (primeira vez, início do expediente ou depois de uma pausa longa) ou ela expirou por inatividade; a Certidão Única só sai com o login do escrevente | Clique em **"Entrar no gov.br"** no aviso, leia o aviso do Crivo, clique em "Abrir o Chrome" e entre no gov.br na janela (seção 7, item 7). A certidão sai sozinha depois. Se aparecer "O Chrome do SIDEB está em uso pelo login ou por outra emissão. Aguarde e tente de novo.", há uma emissão ou outro login em andamento: espere e clique de novo. Se aparecer "Não foi possível abrir o Google Chrome. Confira se ele está instalado.", veja a linha do `chrome.exe` acima. |
| A janela do Chrome aberta pelo "Entrar no gov.br" não fecha, ou fechou e o aviso voltou | O login ainda não terminou (inclusive o segundo fator), ou o SIDEB não chegou à tela de emissão; ou a janela foi fechada antes do fim; ou passaram 10 minutos | Conclua o login na janela: o Crivo a fecha sozinho quando o SIDEB abre a tela de emissão. Se ela fechou antes ou o tempo passou, clique em "Entrar no gov.br" de novo; nada se perde. Se a janela ficar parada numa tela de erro do gov.br, feche-a e repita. |
| Cliquei em **"Baixar PDF"** (ou "Baixar" na aba Acervo) e nada acontece | Versão anterior à **0.1.17** — o app não conseguia abrir o download | Atualize pelo aviso de versão nova ("Reiniciar e atualizar"). Até lá, na aba Painel de Certidões o botão **"Baixar lote (.zip)"** funciona. |
| O PDF ou o Word baixado/exportado **não abriu sozinho** | Não há programa padrão no Windows para `.pdf` ou `.docx`, ou o antivírus bloqueou a abertura (o app abre a pasta Downloads com o arquivo marcado); ou foram mais de três arquivos em um minuto, e os demais ficam em Downloads sem abrir | O arquivo está em **Downloads**. Para abrir sozinho nas próximas vezes, a TI define o leitor de PDF e o Word como programas padrão. |
| Certidão falhou com mensagem de portal | Portal instável ou dado inválido | Leia a mensagem no painel; temporária = espere a nova tentativa; definitiva = corrija o dado e emita de novo. |
| "modo somente-leitura" inesperado | Sem internet há dias, ou assinatura inativa | Reconecte, entre de novo; confira a assinatura com a Crivo. |
| Perdeu a senha de backup | — | Os backups antigos **não** têm recuperação. Defina uma senha nova na tela Manutenção e faça um backup novo imediatamente. |

**Reset completo (último recurso — apaga os dados deste computador):** só
depois de um backup bem-sucedido, feche o app e apague a pasta
`%LOCALAPPDATA%/CrivoDesktop`. Na próxima abertura o app monta um banco vazio;
restaure o backup pela tela Manutenção.

**O que mandar para o suporte da Crivo:** versão do app, o que estava fazendo,
a mensagem exata da tela e o log do aplicativo. Nunca mande o backup nem a
senha de backup.

Quando a tela de abertura mostra um erro, há dois botões abaixo de "Tentar
novamente":

- **"Copiar relatório para o suporte":** copia a versão do app e o trecho final
  do log. Cole na conversa ou no e-mail com o suporte. No relatório, o nome da
  sua conta do Windows aparece trocado por `<usuario>` nos caminhos de pasta.
- **"Mostrar arquivo de log":** abre a pasta com o arquivo já selecionado. É o
  log inteiro, sem a troca do nome da conta.

Com o app aberto, o log fica em
`%LOCALAPPDATA%/com.crivonotarial.desktop/logs/`. O log não contém CPF, nome
de pessoa qualificada nem conteúdo de documento. O arquivo inteiro pode conter
caminhos de pasta do Windows, e um caminho carrega o nome da sua conta de
usuário.

## Quando um escrevente deixa o cartório

A sessão do gov.br de cada escrevente fica guardada pelo Chrome no computador,
na conta do Windows em que ele trabalhava. Ao desligar o escrevente, trocar o
computador de mãos ou devolver uma máquina:

1. Com a conta do Windows dele aberta, entre no Crivo Desktop → **Certidões** →
   aba **Painel** e clique em **"Sair do gov.br e remover o perfil"**. O botão
   está na linha "gov.br: sessão ativa neste computador" e também no aviso "Para
   emitir a Certidão Única Sefaz/PGE-SP, entre no gov.br neste computador."
   (sempre que o perfil existir no computador, mesmo que a sessão já tenha
   expirado: os cookies podem continuar no perfil). O Titular também pode
   remover em **Configurações → aba Crivo Desktop → "Sessão gov.br (SIDEB)"**.
   Confirme. O Crivo apaga a pasta do perfil do Chrome dedicada ao SIDEB, com o
   que o gov.br gravou nela. Se o escrevente já saiu e a conta do Windows
   continua, quem tiver acesso a ela (o Titular) abre o Crivo Desktop com essa
   conta e faz o mesmo.
2. As Certidões Únicas que estavam esperando na fila ficam "Aguardando login no
   gov.br" até alguém entrar no gov.br de novo.
3. Se a conta do Windows do escrevente for apagada do computador, o perfil vai
   junto com a pasta do usuário.
4. O botão não encerra a sessão do SIDEB no servidor. Sem os cookies que ficavam
   no perfil removido, ninguém consegue usá-la, e ela expira sozinha por
   inatividade.
5. Anote a data da remoção no controle interno do cartório sobre os acessos de
   quem sai. As certidões já emitidas continuam no Acervo, com a validade de 90
   dias; cada uma guarda o instante do login do gov.br que a emitiu (sem nome
   nem CPF), que o cartório pode cruzar com o próprio registro de quem usava
   aquela conta do Windows.

