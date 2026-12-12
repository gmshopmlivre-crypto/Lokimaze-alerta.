LOKIMAZE ALERTS — versão 1

Teste no computador: instale Node.js (nodejs.org), extraia o ZIP, abra o terminal na pasta e execute npm start. Não precisa instalar dependências. O terminal mostra a chave privada. Abra http://localhost:3000 para o público, /obs?key=SUA_CHAVE para o OBS e /admin?key=SUA_CHAVE para o painel. Substitua SUA_CHAVE pela chave real.

Para funcionar pela internet: publique os arquivos em um repositório privado no GitHub e crie um Web Service no Render (render.com), usando esse repositório. Build command: npm install. Start command: npm start. Defina a variável de ambiente ADMIN_KEY com uma senha longa aleatória, sem espaços. Use o endereço HTTPS fornecido pelo serviço no lugar de http://localhost:3000. Planos gratuitos podem suspender o servidor, limitar uso ou mudar; confirme disponibilidade. Não compartilhe a chave privada. Não há banco de dados: configurações e intervalo reiniciam quando o servidor reinicia.

OBS: Fontes > + > Navegador. Cole o endereço /obs?key=SUA_CHAVE. Largura 800, altura 180. Marque controlar áudio pelo OBS se quiser ajustar no mixer. Desmarque desligar fonte quando não visível se quiser receber alertas em outras cenas (mantenha a fonte ativa). Teste pelo painel. A voz é sintética em português. O áudio depende das permissões de reprodução do OBS.
