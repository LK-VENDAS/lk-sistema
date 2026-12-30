# L.K IMPORTS · Sistema de Gestão

Sistema web de empréstimos, vendas de iPhone (diária, semanal, quinzenal, mensal e à vista, com troca), avaliação de aparelhos, estoque, banco de clientes, cobrança do dia, caixa e relatórios.

- **Site:** GitHub Pages (grátis).
- **Banco de dados e login:** Firebase (Firestore + Authentication).
- **Segurança:** todo registro é cifrado com AES‑256 **no navegador**, com uma chave que vem da sua senha. No Firestore só ficam textos cifrados (`iv`, `ct`). Nem o Google nem quem vir o código lê seus clientes.

---

## Arquivos do repositório

| Arquivo | Para que serve |
|---|---|
| `index.html` | O sistema inteiro (telas, cálculos, relatórios). |
| `firebase-config.js` | **Você edita:** a configuração do seu projeto Firebase e o e‑mail do administrador. |
| `firestore.rules` | **Você edita o e‑mail:** regras que só deixam o administrador ler e gravar. |
| `firebase.json`, `.firebaserc`, `firestore.indexes.json` | Só para quem quiser usar o Firebase CLI (opcional). |
| `.nojekyll` | Faz o GitHub Pages publicar os arquivos como estão (opcional). |
| `.gitignore` | Impede que backups sejam enviados ao GitHub por engano. |

---

## Parte 1 · Firebase (≈10 min)

1. **Criar o projeto.** Acesse <https://console.firebase.google.com> → **Adicionar projeto** → nome, por exemplo `lk-sistema`. O Google Analytics pode ficar desativado.
2. **Registrar o app Web.** Na página do projeto, clique no ícone **`</>`** (Web) → apelido `lk-site` → **Registrar app**. Não precisa marcar o Firebase Hosting.
   Copie o bloco `firebaseConfig` que aparece (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId) e cole os valores em **`firebase-config.js`**, dentro de `config`.
3. **Ativar o login.** Menu **Authentication** → **Começar** → aba **Método de login** → **E-mail/senha** → ative só a primeira chave → **Salvar**.
4. **Criar o banco.** Menu **Firestore Database** → **Criar banco de dados** → local **`southamerica-east1 (São Paulo)`** → **Iniciar no modo de produção** → **Criar**.
5. **Escolher o e‑mail do administrador.** Pode ser qualquer e‑mail seu (o sistema não envia e‑mails). Coloque o mesmo e‑mail em dois lugares:
   - `firebase-config.js` → `usuarios: { "ADMIN-LK": "seu-email@exemplo.com" }`
   - `firestore.rules` → `request.auth.token.email in ['seu-email@exemplo.com']`
6. **Publicar as regras.** Firestore Database → aba **Regras** → apague o que estiver lá, cole todo o conteúdo de `firestore.rules` → **Publicar**.

> A `apiKey` do Firebase **não é segredo**: ela só identifica o projeto. Quem protege os dados são as regras do passo 6, o login e a criptografia.

## Parte 2 · GitHub Pages (≈5 min)

7. **Criar o repositório.** Em <https://github.com/new> → nome `lk-sistema` → **Public** → **Create repository**.
   (No plano gratuito o GitHub Pages exige repositório público. Isso expõe só o código, nunca os dados.)
8. **Enviar os arquivos.** Na página do repositório → **Add file → Upload files** → arraste **todos** os arquivos desta pasta (com o `firebase-config.js` já preenchido) → **Commit changes**.
   Se o `.nojekyll` ou o `.firebaserc` não forem junto (arquivos ocultos), tudo bem: são opcionais.
9. **Ligar o site.** **Settings → Pages** → em *Build and deployment*, Source: **Deploy from a branch** → Branch: **main** e pasta **/ (root)** → **Save**.
   Em 1 a 2 minutos o endereço aparece no topo da página: `https://SEU-USUARIO.github.io/lk-sistema/`.

## Parte 3 · Ligar o site ao Firebase e primeiro acesso

10. **Autorizar o domínio.** Firebase → **Authentication → Configurações → Domínios autorizados → Adicionar domínio** → `SEU-USUARIO.github.io` (sem `https://` e sem `/lk-sistema`).
11. **Criar a conta do administrador.** Abra o site → digite o usuário `ADMIN-LK` e a **senha inicial** → clique em **“Primeiro acesso: criar a conta no Firebase”**. O sistema cria a conta e entra.
    Nas próximas vezes use só **Entrar no sistema**.
12. **Trocar a senha (obrigatório).** Dentro do sistema: **Configurações → Alterar senha** (mínimo de 10 caracteres). Como o código é público, a senha inicial não deve continuar em uso. A troca atualiza o Firebase e recifra todos os dados.
13. **Novos cadastros (inscrição).** Firebase → **Authentication → Configurações → Ações do usuário** (*User actions*) → **Ativar criação (inscrição)**. Deixe **marcado** se for usar o Portal do cliente (os clientes criam o próprio acesso; as regras do Firestore impedem que vejam qualquer dado da empresa). Desmarque só se não for usar o portal.
    Mesmo sem isso, as regras do Firestore só aceitam o e‑mail do administrador — este passo é uma camada extra.

## Parte 4 · Trazer os dados que já existem

14. No sistema antigo (o site no Claude): **Configurações → Backup cifrado** e salve o arquivo.
15. No sistema novo: **Configurações → Restaurar / importar** → escolha o arquivo.
    Se as senhas forem diferentes, o sistema pede a senha usada quando o backup foi gerado.
    O backup do sistema antigo de empréstimos (“Gestão de Empréstimos”) também é aceito.

---

## Atualizar o sistema depois

Quando uma atualização trouxer um `firestore.rules` novo, cole o conteúdo dele de novo em **Firebase → Firestore Database → Regras → Publicar**. Sem isso, a parte nova do sistema não consegue gravar (o resto continua funcionando).

### Histórico de versões
- **30/12/2026** — **Equipe e acessos** (Controle): logins para funcionários, cada um só com as telas liberadas (ex.: Cobrança do dia, Avaliação, Estoque, Simulador, Banco de clientes e Mapa). Conta própria no Firebase, chave dos dados selada só para ele, permissões checadas pelo Firebase, ações na Auditoria com o nome dele, suspensão na hora. **Precisa publicar o novo firestore.rules.**
- **29/12/2026 (2)** — **Gasto × retorno** nos painéis de empréstimos e de vendas de iPhone: gasto real (dinheiro emprestado / custo dos aparelhos vendidos), quanto já voltou para o caixa, quanto falta para empatar e o retorno se todos pagarem, com barra comparativa. Só visualização; contratos e vendas canceladas ficam fora. Sem mudança no banco nem nas regras.
- **29/12/2026** — novo **Mapa de clientes** (Pessoas): cada cliente no endereço do cadastro, com satélite, mapa simplificado e ruas; pinos coloridos pela situação (em atraso, vence hoje, em breve, em dia, quitado, sem contrato); painel do cliente com dias de atraso, valor vencido, parcelas pagas, contratos, próximas movimentações, “Recebi”, cobrança e pedido de localização pelo WhatsApp, rota, Street View e Google Earth; ajuste do ponto arrastando ou colando o link do Google Maps; rota de cobrança com até 10 paradas; localização automática de clientes novos. **Sem mudança nas regras do Firestore.**
- **26/12/2026** — **Portal do cliente**: Área do cliente (`cliente.html`) com criação de acesso, cadastro com fiador e documentos, análise e aprovação pelo ADMIN-LK, painel com contratos e atrasos, simulação de compra/upgrade, avaliação do próprio iPhone, catálogo sem dados internos e simulações salvas. No painel: módulo **Portal do cliente**, publicação automática, resposta às simulações, convite pelo WhatsApp e **proposta com link** no WhatsApp. Regras do Firestore com as coleções do portal.
- **18/12/2026 (5)** — **Payback refeito**: por padrão, capital = custo do aparelho − entrada e cada parcela pelo valor exato do simulador; lucro = entrada + parcelas − custo do aparelho. Botão “Com imposto e custos da operação” mostra o lucro líquido, e o demonstrativo “Do lucro bruto ao lucro líquido” explica cada desconto.
- **18/12/2026 (4)** — **Correção do payback**: cada parcela entra pelo valor exato calculado no simulador (com os juros, inclusive taxa editada), e o capital é o mesmo “Capital que você empata” do resumo. O imposto passa a aparecer no lucro final e num cenário à parte.
- **18/12/2026 (3)** — **Payback** no Simulador de parcelas: ícone ao lado de cada opção, no simulador livre (diárias, semanais, quinzenais e mensais), no resumo da proposta e na aba Lucro interno. Mostra em qual parcela o capital volta, a data, o saldo parcela a parcela, o cenário com inadimplência e o lucro depois do payback. Informação interna: não vai para o PDF nem para o WhatsApp do cliente.
- **18/12/2026 (2)** — **Simulador livre de parcelas**: a taxa recomendada agora desce aos poucos entre os prazos da tabela (antes caía de uma vez de 8x para 9x, e 9x saía mais barato no total que 8x). A taxa virou um campo editável (ao mês ou por parcela), com a recomendada sempre visível e o botão “Voltar para a recomendada”. Propostas guardam a taxa usada.
- **18/12/2026** — novo **Bloqueio de aparelhos** (Controle): cadastro por número de série e IMEI (com validação), vínculo com venda ou empréstimo, política de aviso e bloqueio por dias de atraso, fila de ações do dia, passo a passo para o Modo Perdido no console do MDM, acordos, histórico por aparelho. Regras do Firestore com a coleção `dispositivos`.
- **17/12/2026** — nova área **Negociação**: Simulador de parcelas (Tabela Price por prazo, simulador livre, lucro interno, projeção de caixa, DRE e comparativo de canais) e **Propostas e negociações** (salvar, enviar no WhatsApp, PDF para o cliente, fechar venda). Correção da porcentagem na proposta de empréstimo (semanal 4 semanas = 1 mês; linha “Juros do contrato”; CET só como nota). Regras do Firestore com a nova coleção `propostas`.
- **11/12/2026** — primeira versão no GitHub Pages + Firebase.


No GitHub, abra o arquivo (por exemplo `index.html`) → ícone de lápis → cole a nova versão → **Commit changes**. O site atualiza em 1 a 2 minutos. Se a tela antiga continuar aparecendo, recarregue com **Ctrl + Shift + R**.

Nunca apague o projeto do Firebase nem troque o `projectId`: é lá que ficam os dados.

## Bloqueio de aparelhos (MDM)

O bloqueio de um iPhone é feito pelo **gerenciamento de dispositivos (MDM)** da Apple, não pelo site. O sistema decide quem avisar, bloquear e liberar e guia cada passo; o comando é dado no console do MDM (ex.: https://business.apple.com) e confirmado no sistema.

1. **Antes de entregar o aparelho:** inscreva-o no Apple Business (ou no seu MDM) como **supervisionado** e colha a assinatura da cláusula de bloqueio no contrato.
2. **No sistema:** Controle → Bloqueio de aparelhos → Cadastrar aparelho (ou pelo botão no detalhe da venda/empréstimo). Informe o **número de série** (Ajustes → Geral → Sobre) e o **IMEI** (*#06#).
3. **Política:** defina com quantos dias de atraso avisar e bloquear, o telefone e a mensagem da tela de bloqueio.
4. **No dia a dia:** a lista “Ações recomendadas hoje” mostra quem avisar, bloquear ou liberar. Siga o passo a passo, execute no console e clique em confirmar.
5. **Quitou:** libere, remova o aparelho do MDM e clique em “Encerrar gestão”.

O bloqueio remoto por dívida é contestado na Justiça brasileira: use só com cláusula assinada e valide o contrato com um advogado.

## Portal do cliente (Área do cliente)

Página separada do painel: `cliente.html` (endereço: `https://lk-vendas.github.io/lk-sistema/cliente.html`). O login do ADMIN-LK continua igual; abaixo dele aparece só um link discreto “Área do cliente”.

**O cliente pode:** criar o acesso; enviar o cadastro (dados, endereço, referências, fiador e documentos com foto); depois de aprovado, ver os contratos e as compras (quanto já pagou, saldo, atrasos e parcelas), simular compra ou upgrade na diária, semanal, quinzenal ou mensal, avaliar o próprio iPhone, ver o catálogo e salvar simulações para a equipe analisar.

**O cliente nunca vê:** custo, IMEI, série, código interno, fornecedor, origem, lucro, parâmetros internos, observações, dados de outros clientes ou qualquer configuração. Ele não altera nada do sistema.

**Segurança:** cadastro, documentos, simulações e extratos são criptografados de ponta a ponta (ECDH P-256 + AES-256-GCM): só o ADMIN-LK e o próprio cliente abrem. A chave privada do ADMIN-LK fica dentro do cofre cifrado; a do cliente, cifrada com a senha dele. A proposta enviada por link é cifrada com uma chave que viaja só no link.

**Para ativar:**
1. Publique o `firestore.rules` novo (Firestore Database → Regras → Publicar).
2. Authentication → Configurações → Ações do usuário → marque **Ativar criação (inscrição)**.
3. No sistema: **Pessoas → Portal do cliente** → informe o WhatsApp de atendimento → **Ativar portal**.
4. Envie o link aos clientes (botão “Compartilhar no WhatsApp” ou “Convidar ao portal” na ficha do cliente).

**No dia a dia:** o contador do menu avisa novos cadastros e simulações. Abra o cadastro, confira os documentos e clique em **Aprovar e vincular** (escolha o cliente já existente no banco ou crie um novo). Catálogo, tabelas e extratos são publicados sozinhos sempre que o sistema está aberto. No Simulador, o botão **Enviar proposta com link** gera o link seguro e abre o WhatsApp do cliente com a mensagem pronta.

## Equipe e acessos (funcionários)

**Onde:** Controle → **Equipe e acessos** (só o ADMIN-LK vê).

**Criar um acesso:** Novo acesso → usuário (ex.: WENDEL), nome, senha inicial (mín. 8, com letras e números) → marque as telas e o que ele pode fazer → Criar acesso. O funcionário entra no mesmo endereço do sistema, na mesma tela de login, com esse usuário e senha. Ele pode trocar a senha dele no ícone de chave, ao lado do cadeado.

**O que o funcionário nunca vê nem faz:** Visão geral, painéis, contratos e vendas (lista), caixa, relatórios gerais, auditoria, portal, bloqueio, propostas, configurações e Equipe. Não exclui, não cancela, não renegocia, não estorna e não dá desconto. O Firebase recusa essas leituras e gravações mesmo que alguém tente por fora das telas.

**Permissões (marcadas por acesso):** confirmar pagamentos (só desfaz o que ele mesmo lançou, até 10 minutos depois) · cadastrar e editar clientes, aparelhos, avaliações e posição no mapa · ver custo e lucro (desmarcado: aparelho cadastrado por ele fica com “custo a informar” para você completar).

**Controle:** tudo o que ele faz aparece na Auditoria com o nome dele entre colchetes. **Suspender** tira o acesso na hora, mesmo com ele conectado. **Nova senha** define outra senha (a antiga para de funcionar). Se você trocar a senha do ADMIN-LK, a equipe continua entrando normalmente.

**Requisito no Firebase:** Authentication → Configurações → “Ativar criação (inscrição)” ligado (o mesmo do Portal do cliente) e o firestore.rules novo publicado.

## Mapa de clientes

**Onde:** Pessoas → **Mapa de clientes** (ou o botão **Ver no mapa** na ficha do cliente).

**Cores:** vermelho pulsando = em atraso · amarelo = vence hoje · dourado = vence nos próximos dias · verde = em dia · roxo = quitado (sem contrato ativo) · cinza = sem contrato. Contorno tracejado = posição aproximada (bairro ou cidade). Pontos muito próximos viram um círculo com o número de clientes: toque para aproximar.

**Primeira abertura:** o sistema localiza sozinho os endereços já cadastrados (aparece “Localizando endereços… X de Y”). Leva cerca de 1 a 3 minutos para todos os clientes, porque o serviço gratuito de endereços aceita 1 consulta por segundo. Pode trabalhar normalmente enquanto isso. Cada posição fica gravada no cadastro do cliente (cifrada, como o resto), então isso acontece só uma vez.

**Clientes novos e mudanças:** ao cadastrar um cliente (no painel ou aprovado pelo Portal) ou mudar o endereço, o ponto aparece ou se move sozinho em segundos. Pagamentos mudam a cor na hora. Se um ponto ajustado à mão tiver o endereço alterado depois, o sistema não move: mostra “Endereço mudou — confira o ponto”.

**Deixar o ponto exato na casa:**
1. Filtro **Conferir posição** mostra quem está aproximado ou sem ponto.
2. Abra o cliente → **Ajustar posição** → arraste o pino dourado até a casa no Satélite (ou toque no lugar) → **Salvar posição**.
3. Ou **Pedir localização**: abre o WhatsApp do cliente pedindo a localização da casa. Quando ele mandar, copie o link e cole em **Ajustar posição** → **Usar** → **Salvar posição**.
4. Se o cadastro tiver o “Link de localização (Google Maps)” completo, o sistema já usa esse ponto.

**Rota de cobrança:** monta no Google Maps a rota com até 10 clientes em atraso ou vencendo hoje (ou do filtro escolhido), na ordem do mais próximo.

**Privacidade:** para localizar, só a rua, o número, o bairro e a cidade são enviados ao serviço público de endereços do OpenStreetMap — nunca nome, CPF ou telefone. Imagens de satélite: Esri/Maxar. Mapas simplificado e de ruas: CARTO/OpenStreetMap.

## No celular

Abra o endereço no Chrome (Android) ou Safari (iPhone) → menu → **Adicionar à tela inicial**. O sistema abre como um aplicativo.

## Alternativa: Firebase Hosting em vez do GitHub Pages (opcional)

```bash
npm install -g firebase-tools
firebase login
# edite .firebaserc trocando SEU-PROJETO pelo projectId
firebase deploy            # publica o site e as regras do Firestore
```
O site fica em `https://SEU-PROJETO.web.app` (esse domínio já vem autorizado no Authentication).

---

## Segurança — como funciona

- **Senha → duas derivações (PBKDF2, 210 mil iterações):** uma gera a chave AES‑256 dos dados; outra, independente, gera a senha da conta no Firebase. O Google nunca recebe sua senha real nem a chave.
- **Regras do Firestore:** só a conta do e‑mail do administrador lê ou grava, e só aceita documentos já cifrados.
- **Sessão:** o login vale só para a aba aberta; o sistema bloqueia sozinho após o tempo de inatividade (padrão 15 min) e após várias senhas erradas.
- **Auditoria:** criações, pagamentos, estornos, exclusões e trocas de senha ficam registrados.

**Se a senha for esquecida, os dados não podem ser recuperados** (nem por você, nem pelo Google). Exporte o **Backup cifrado** com frequência e guarde fora do computador. Não use “redefinir senha” no console do Firebase: isso não muda a chave dos dados.

## Limites do plano gratuito (Spark)

Por dia: 50 mil leituras, 20 mil gravações e 20 mil exclusões; 1 GiB de armazenamento. Cada login lê todos os registros uma vez, então o plano gratuito atende bem uma operação pequena/média. Fotos de documentos dos clientes ocupam mais espaço: o sistema comprime as imagens e limita cada registro a menos de 1 MB.

## Problemas comuns

| Mensagem | O que fazer |
|---|---|
| “Firebase não configurado” | Confira `firebase-config.js` (a `apiKey` não pode conter `COLE_AQUI`). |
| “Este endereço não está autorizado no Firebase” | Passo 10. |
| “Ative o login por E-mail/senha” | Passo 3. |
| “As regras do Firestore recusaram o acesso” | O e‑mail em `firestore.rules` precisa ser idêntico ao de `firebase-config.js` (passos 5 e 6). |
| “A conta já existe” | A conta já foi criada: use **Entrar no sistema**. |
| “Usuário ou senha incorretos” | Confira maiúsculas, espaços e ponto final copiados por engano. |
