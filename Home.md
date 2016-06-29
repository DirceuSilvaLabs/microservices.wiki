# Encontrei problemas
Caso tenha encotrado algum problema, erro ou bug, favor abrir um issue. 
Você poderá abrir um issue por aqui: [Abertura de issue](https://github.com/INAP-LABS/noc-orchestrator/issues) .

# Desejo contribuir com o projeto
Agradecemos qualquer ajuda no projeto: Melhoria de código, inclusão de novas funcionalidades, tradução, melhoria na documentação, etc...
É importante ressaltar o seguinte:
* A melhoria que você quer fazer, existe issue para ela? Se não existir, comece criando o issue correspondente.
* Caso já exista issue(s), continue a leitura e descubra como você poderá ajudar.

Veja como você pode ajudar:

### SOU do time de desenvolvimento
Para os desenvolvedores que já fazem parte do time de desenvolviemto, recomendamos os seguintes passos:
* Existe um issue aberto para a atividade?
 * Se **NÃO**: Crie um issue e guarde o número dele
 * Se **SIM**: Obtenha o numero do issue. Será necessário!  Outro ponto importante é você verificar se já não existe alguem trabalhando nesse issue ou se já não existe branch aberto para ele. Se existir, converse antes com o desenvolvedor reponsável pelo branch.
* **Obtenha a ultima versão do master** via *git pull*. Para isto, execute na sua máquina:
 * git pull origin master
 * Lembrando que você sempre pode alterar o branch ativo do seu repositório local. Para mudar para um branch existente, você executa o comando git checkout <branch>.
* **Crie um branch** relativo ao issue (**no exemplo, XX representa o número do issue**)
 * git checkout -b issue**XX**
* Verifique se você está no branch correto:
 * git branch
* **Faça o que deve ser feito localmente, dentro do seu branch**
* De tempos em tempos, **envie as alterações para o github**. Sempre verifique se você deve alterar algo no .gitignore (evite ser muito permissivo).
 * git add .
 * git commit --all -m "issue**XX** - Realizado tal, tal, e tal...."
 * git push origin issue3**XX**
* **Já finalizou?** Isto é, já enviou tudo? Se sim...
 * **Abra o pull request** - [PullRequest](https://github.com/INAP-LABS/noc-orchestrator/pulls)


### NÃO SOU do time de desenvolvimento
Crie um fork do projeto, realize as alterações ou contribuições que ache adequada e abra um pull request para nós. Agradecemos a ajuda desde já!