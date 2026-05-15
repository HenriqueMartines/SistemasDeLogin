# 🌐 Gerenciamento de Serviços de Redes - Projeto Full-Stack
## Infraestrutura e Virtualização
Para criar o ambiente de servidor, utilizei o Oracle VirtualBox e usei o ubuntu do Linux.  


Host Virtual: Máquina configurada como user-VirtualBox.  


Sistema Operacional: Ubuntu 24.04.4 LTS devidamente operacional.  


Manutenção: Realizei a atualização completa dos repositórios através do comando sudo apt upgrade && update para garantir a segurança do sistema.

<img width="602" height="113" alt="image" src="https://github.com/user-attachments/assets/45575b2a-c064-4478-a1fe-d1106c119cbd" />

## 🛠️ Preparando as ferramentas pra passar arquivos
Pra conseguir mexer nos arquivos e configurar o FTP que o professor pediu, eu dei uma organizada nas ferramentas no meu Windows:

Download do FileZilla: Baixei o instalador do FileZilla Client (versão 64-bit) no meu PC.

Pra que serve: Essa ferramenta é a que a gente usa pra enviar e receber arquivos do servidor (a VM) de um jeito mais fácil.


Outro jeito que usei: Além de planejar o uso do FTP, eu também arrastei as pastas direto pelo VS Code pra ganhar tempo na hora de organizar o projeto.

<img width="1180" height="585" alt="image" src="https://github.com/user-attachments/assets/e6484bc9-f837-41cd-acb5-ba0608dd89ed" />

## Criando o Site (Servidor Web com Flask)
Fiz um sistema de login usando Python e um framework chamado Flask.

## O que tem no código (app.py)
Configurei o site pra rodar na porta 8000 e aceitar conexões de qualquer lugar.


Quem pode entrar: Só entra quem colocar o usuário "Henrique" e a senha "1234".


Mensagens: Se acertar, aparece "ACESSO LIBERADO ✅", se errar aparece "ACESSO NEGADO ❌".


Páginas: Fiz uma rota pra página inicial carregar o index.html e outra pro login funcionar.

<img width="567" height="600" alt="image" src="https://github.com/user-attachments/assets/d40a8af3-16b9-45ce-a503-8a1c68b69396" />

<img width="1772" height="805" alt="Captura de tela 2026-04-24 081836" src="https://github.com/user-attachments/assets/d6d93f86-ff6b-4d10-990c-1a743a9e363e" />

# Design e Estilização (style.css)
Layout: Apliquei Flexbox para garantir que o formulário de login ficasse perfeitamente centralizado na tela. 

 Personalização: Defini um fundo dinâmico utilizando uma URL externa de imagem, cobrindo toda a área visível (100vh).
 

 <img width="1018" height="914" alt="image" src="https://github.com/user-attachments/assets/afdbecdd-12bc-4f33-9dd0-3f077289b605" />

 ## Como ficou depois o site
 <img width="1903" height="1026" alt="Captura de tela 2026-04-24 081758" src="https://github.com/user-attachments/assets/3d4afda1-3969-4772-b598-3e68573d6f0d" />

 Conectei meu Windows direto no Linux da máquina virtual pra facilitar.  


Acesso fácil: Usei o terminal do Windows pra entrar no IP 127.0.0.1 pela porta 2222.  


VS Code: Instalei uma extensão chamada Remote-SSH pra conseguir escrever meu código direto no Linux sem sair do Windows.

## 💻 Colocando o site pra rodar

Arquivos: Criei uma pasta chamada henrique no Linux e joguei meus arquivos do Windows pra lá.

Instalando o Flask: Tive que baixar o Flask na VM usando o comando sudo apt install python3-flask.

Dando o play: Rodei o comando python3 app.py e pronto, o site abriu no navegador da VirtualBox.

<img width="563" height="596" alt="image" src="https://github.com/user-attachments/assets/f972a637-4291-4818-be10-87f73605bd35" />
<img width="604" height="421" alt="image" src="https://github.com/user-attachments/assets/33be9714-74ad-466b-90ef-dab4ffeac99a" />

## Deixando o servidor pronto para acesso remoto
Para eu conseguir mexer no servidor e mandar arquivos pela rede, configurei uns esquemas de segurança e redirecionamento no computador:

## Instalando o SSH e SFTP
Fui direto no terminal do Ubuntu para instalar e testar o serviço que permite o acesso de longe:

O que eu instalei: Baixei os pacotes openssh-server e openssh-sftp-server. Eles servem para deixar a conexão segura e permitir que eu envie arquivos direto para a VM.

Tá rodando?: Verifiquei e o serviço ssh.service está ativado e funcionando direitinho .

Porta de entrada: O servidor ficou configurado para "ouvir" qualquer pedido de conexão pela porta padrão 22.

<img width="817" height="483" alt="image" src="https://github.com/user-attachments/assets/201ed41d-8d78-42d8-9462-25a1446e8d63" />
<img width="824" height="498" alt="image" src="https://github.com/user-attachments/assets/6d9a5d73-f09d-46eb-bba9-f36825ebc6b8" />
<img width="831" height="446" alt="image" src="https://github.com/user-attachments/assets/a754b095-7cef-4b5d-8cd0-b2335b566f2a" />
<img width="833" height="489" alt="image" src="https://github.com/user-attachments/assets/26adc810-5321-4640-a142-906731df7205" />

## Testando com entrar em outro pc
A parte mais legal foi testar se as máquinas conversavam entre si na mesma rede.

Meu IP: Vi que o endereço da minha máquina na rede era 10.87.38.23.

entrando: Entrei no PC da minha amiga Livia pelo SSH usando o comando ssh -p 22 livia@10.87.38.26.

Auterando o site dela: Pra provar que eu tinha acesso total, mudei o fundo do site dela e coloquei uma imagem do Naruto e Sasuke. e antes era uma da Hello kitty

<img width="695" height="92" alt="Captura de tela 2026-04-24 111347" src="https://github.com/user-attachments/assets/f0b7bc85-4c6d-4046-a3df-1e36155e66c0" />
<img width="607" height="64" alt="Captura de tela 2026-04-24 111359" src="https://github.com/user-attachments/assets/e719a10a-513f-49a6-b269-850a098c5a41" />
<img width="453" height="90" alt="Captura de tela 2026-04-24 111414" src="https://github.com/user-attachments/assets/c0271ebe-5176-47cf-bc7d-345d7e533d4e" />
<img width="1155" height="751" alt="Captura de tela 2026-04-24 111547" src="https://github.com/user-attachments/assets/daf73856-6073-41fa-8ee0-b7e78527d5b4" />

# ANTES

<img width="832" height="448" alt="image" src="https://github.com/user-attachments/assets/f112dddf-15cd-4cd4-8771-f1093ec015ce" />

# DEPOIS

<img width="1273" height="795" alt="image" src="https://github.com/user-attachments/assets/545f5522-64b0-4376-a55f-4bf7d76e5d10" />


