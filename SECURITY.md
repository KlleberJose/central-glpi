# Segurança

A Central GLPI é uma ferramenta de operação local que pode alterar chamados reais. Utilize somente em ambientes nos quais tenha autorização administrativa e funcional.

- Nunca envie senhas, tokens, cookies, cache/perfil de navegador, configurações privadas, logs de produção ou dados pessoais ao GitHub.
- Revise o status e o diff antes de cada commit; não use `git add -f` para dados ignorados.
- Não exponha a porta loopback do servidor local nem compartilhe o perfil Chrome.
- Comece em homologação e use a simulação sem escrita. Confira um piloto antes de qualquer lote real.
- Reporte falhas de segurança de forma privada ao responsável pelo repositório, inicialmente com uma descrição sem detalhes sensíveis.
- Se uma credencial tiver sido publicada, revogue/rotacione-a e trate o incidente com a equipe responsável; apagar o arquivo do último commit não remove o histórico.

A edição pública não inclui autorização de acesso a qualquer servidor GLPI. A responsabilidade de homologar o uso na instalação de destino é do operador autorizado.
