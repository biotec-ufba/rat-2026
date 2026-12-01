# RAT 2026 estático / offline

Esta é a versão atual solicitada. Publique **somente esta pasta `docs`** no GitHub Pages: Settings → Pages → Deploy from a branch → branch escolhida → `/docs`. Não publique `instance`, bancos, backups ou JSON preenchidos. Não foi realizada publicação: nenhum repositório GitHub foi informado.

Abra `index.html` para uso local. No GitHub Pages, após o primeiro acesso com internet, os arquivos da aplicação ficam disponíveis offline pelo service worker. A consulta Crossref precisa de internet; entrada manual funciona offline. Sem Python ou servidor de aplicação.

Docentes selecionam seu nome, preenchem os oito módulos e clicam em **Gerar JSON para envio**. O navegador baixa `RAT-2026-MATRICULA.json`. O docente deve anexá-lo manualmente ao e-mail do departamento. O endereço de destino não foi informado; não há envio automático.

A chefia usa o botão abaixo da seleção e informa a data de acesso **DDMMAAAA**, no fuso America/Bahia. Exemplo: em 30/11/2026, `30112026`. Não é autenticação segura: código e lógica são públicos. Não há senha individual nem isolamento contra outra pessoa usando o mesmo navegador.

A chefia importa cada JSON recebido em **Docentes e relatórios**. O arquivo é validado e substitui a cópia anterior da mesma matrícula somente após confirmação. A consolidação da chefia usa apenas relatórios importados, separadamente dos rascunhos locais. A importação não comprova autoria do arquivo. Validação/devolução formal da versão servidor não se aplica; comunicação ocorre por e-mail.

Persistência: localStorage neste navegador e endereço. Não sincroniza dispositivos nem envia dados ao GitHub. Limpar dados do navegador, modo privado ou trocar de endereço pode perder acesso aos rascunhos. Exporte JSON regularmente. Importar o JSON no perfil correspondente restaura o preenchimento. Guarde também os arquivos recebidos pela chefia como cópia de segurança.

PDF: botão **Imprimir / PDF**, escolhendo Salvar como PDF no navegador. Excel: exportação **CSV UTF-8 com ponto e vírgula**, aberta no Excel, não XLSX. O servidor Python anterior continua preservado fora de `docs` com exportação XLSX, mas não é necessário nem utilizado nesta versão estática.

O catálogo público contém apenas nome e matrícula dos 13 docentes fornecidos. Datas de nascimento, admissão e outros dados pessoais da tabela não foram embutidos. Classe e regime de trabalho não foram inferidos de cargo ou regime jurídico.

Verificação: sintaxe JavaScript e teste local do catálogo, CRUD e separação entre rascunhos e importados. A publicação GitHub Pages e o funcionamento offline após instalação do service worker precisam ser conferidos no endereço definitivo.
