# ClinSi — versão local

Aplicativo web responsivo (PWA) para iPhone, iPad, tablet e computador. Esta primeira versão salva os cadastros exclusivamente no armazenamento local do navegador, usando IndexedDB. Não utiliza Supabase, servidor, login ou sincronização em nuvem.

## Funcionalidades

- Página inicial com busca por nome e botão Novo cliente.
- Cadastro e edição de nome, endereço, CPF, profissão, nascimento, telefone e e-mail.
- Fotos pré-procedimento, pós-procedimento e acompanhamento, com data. As imagens são reduzidas antes do armazenamento para economizar espaço.
- Documentos com título, conteúdo, anexo PDF/imagem e assinatura desenhada na tela.
- Evolução com queixas, tratamento proposto e realizado, observações e produtos utilizados, quantidades, unidade, lote e validade.
- Exclusão de cadastro.
- Exportação e importação de backup em JSON.

## Rodar no computador

1. Instale Node.js 20 ou superior.
2. Abra um terminal nesta pasta.
3. Execute `npm install`.
4. Execute `npm run dev`.
5. Abra o endereço mostrado no terminal.

## Testar no iPhone ou iPad

Para testar pelo Wi-Fi local, computador e dispositivo devem estar na mesma rede. Execute `npm run dev -- --host 0.0.0.0` e abra no Safari o endereço de rede local indicado pelo Vite. Para uso contínuo no iPhone/iPad, publique o projeto em HTTPS (por exemplo, GitHub Pages) e use Compartilhar → Adicionar à Tela de Início.

## Onde os dados ficam

Os dados ficam no IndexedDB do navegador e do dispositivo onde foram cadastrados. Não são enviados para a internet. Abrir o ClinSi em outro dispositivo ou em outro navegador não mostrará os mesmos cadastros. Limpar os dados do site/navegador pode apagar os registros.

Use **Exportar backup** regularmente e guarde o arquivo JSON em local seguro. Para restaurar, use **Importar backup**. A importação substitui os cadastros atualmente armazenados neste navegador.

## Atenção sobre privacidade e segurança

Esta versão é um protótipo local para testes. O armazenamento local não oferece controle de acesso por usuário, criptografia própria, sincronização ou backup automático. Um aparelho compartilhado ou desbloqueado pode expor informações. Não utilize dados reais de clientes até avaliar os riscos, proteger o dispositivo com senha/biometria, definir rotina de backup e validar os requisitos legais e profissionais aplicáveis. Dados de saúde e fotografias clínicas exigem cuidados especiais conforme a LGPD.

A assinatura desenhada na tela é uma evidência eletrônica simples, não assinatura digital certificada ICP-Brasil.

## Publicar no GitHub Pages

1. Crie um repositório `clinsi` e envie os arquivos desta pasta.
2. Em Settings → Pages → Build and deployment, selecione GitHub Actions.
3. Envie um commit para a branch `main`; o workflow `.github/workflows/deploy.yml` publicará o site.
4. Abra a URL publicada no Safari e adicione à Tela de Início.

A hospedagem entrega os arquivos do aplicativo, mas os cadastros continuam salvos localmente no navegador de cada dispositivo.
