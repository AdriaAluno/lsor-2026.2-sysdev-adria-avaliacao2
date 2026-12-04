# CADERNO DE RESPOSTAS: AVALIAÇÃO PRÁTICA II

**Disciplina:** Laboratório de Sistemas Operacionais e Redes (LSOR)
**Professor:** Alaelson Jatobá
**Semestre Letivo:** 2026.02
**Curso:** Técnico Integrado em Desenvolvimento de Sistemas

---

## Identificação do Aluno

- **Nome completo:** Adria Tavares da Silva
- **Matrícula:** 2024335585
- **Usuário administrativo na VM:** `administrador`
- **Usuário pessoal criado na VM:** `adriasilva`
- **Repositório no GitHub:** http://github.com/AdriaAluno/lsor-2026.2-sysdev-adria-avaliacao2/edit/main/Avaliacao2.md.md
- **Data de realização:** 23/11/2026

> **Atenção:** os comandos e as interpretações abaixo estão preparados para execução. Substitua os campos entre colchetes pelos valores reais obtidos na sua VM e inclua os prints verdadeiros na pasta `prints/`. Não use saídas ou capturas simuladas.

---

## QUESTÃO 1 — Importação da VM no VirtualBox

**Procedimentos realizados:**

1. Copiar o arquivo `UbuntuAvaliacao2.ova` do compartilhamento `\\172.20.22.21\public\avaliacao2` para a pasta individual do aluno.
2. No VirtualBox, selecionar **Arquivo → Importar Appliance** e importar o arquivo `.ova`.
3. Definir o nome da máquina virtual como `avaliacao2-adriasilva` e a pasta-base como `C:\2026.2\SysDevTech\VM\AdriaTavares`.
4. Conferir as configurações de memória RAM (768 MB), processadores (1 CPU) e rede (Adaptador 1 em NAT).
5. Criar, se possível, um snapshot chamado `inicio`.
6. Iniciar a VM e entrar com o usuário `administrador`.

**Comandos:** não se aplica; a importação é realizada pela interface gráfica do VirtualBox.

**Print:**

![Q1 - VM importada](prints/q1_vm_importada.png)

**Interpretação:** a máquina virtual deve aparecer no VirtualBox com o nome definido, 768 MB de memória e 1 CPU. O console deve mostrar que o login foi realizado com o usuário `administrador`.

---

## QUESTÃO 2 — Diagnóstico da Rede da VM (NAT)

**Comandos executados:**

```bash
ip addr show
ip route

ping -c 4 127.0.0.1
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

**Tabela de diagnóstico:**

| Interface | IP / prefixo | Endereço MAC | Gateway padrão |
|---|---|---|---|
| `[INTERFACE DA VM]` | `10.0.2.15/24`* | `[MAC MOSTRADO PELO IP ADDR]` | `10.0.2.2`* |

\* Valores esperados na configuração NAT padrão do VirtualBox. Confirme-os com a saída real de `ip addr show` e `ip route` antes de entregar.

**Interpretação:** o endereço `127.0.0.1` testa a própria pilha de rede da máquina. O endereço `10.0.2.2` testa a comunicação com o gateway NAT do VirtualBox. O endereço `8.8.8.8` testa a conectividade com um IP externo, enquanto `google.com` também depende da resolução de nomes DNS. Se os três primeiros testes funcionarem e o último falhar, o problema provavelmente está na resolução DNS.

**Prints:**

![Q2 - Endereços e rotas](prints/q2_ip_addr.png)

![Q2 - Testes de conectividade](prints/q2_ping_1.png)
![Q2 - Testes de conectividade2](prints/q2_ping_2.png)
---

## QUESTÃO 3 — Acesso Remoto por SSH com Redirecionamento de Portas

**No PowerShell do Windows, verificar a porta antes da configuração:**

```powershell
netstat -an | findstr 5222
```

**Regra de redirecionamento configurada no VirtualBox:**

| Nome | Protocolo | IP do hospedeiro | Porta do hospedeiro | IP do convidado | Porta do convidado |
|---|---|---|---:|---|---:|
| SSH | TCP | 127.0.0.1 | 5222 | 10.0.2.15 | 22 |

**Depois de criar a regra, verificar a porta:**

```powershell
netstat -an | findstr 5222
```

**Conectar à VM:**

```powershell
ssh -p 5222 administrador@127.0.0.1
```

**Dentro da sessão SSH:**

```bash
w
```

**Interpretação:** antes da configuração, a porta 5222 não deve apresentar uma conexão em estado `LISTENING`. Depois da criação da regra NAT, a porta do hospedeiro deve aparecer como disponível para receber conexões. A conexão SSH por `127.0.0.1:5222` encaminha o acesso para a porta 22 da VM. O comando `w` permite verificar a sessão remota, que deve aparecer associada a um terminal como `pts/0`.

**Prints:**

![Q3 - Porta antes da regra](prints/q3_netstat_antes.png)

![Q3 - Regra NAT do VirtualBox](prints/q3_regra_virtualbox.png)

![Q3 - Porta em escuta](prints/q3_netstat_listening.png)

![Q3 - Sessão SSH](prints/q3_ssh_w.png)

---

## QUESTÃO 4 — Criação dos Usuários

**Comandos executados como `administrador`:**

```bash
sudo adduser ana
sudo adduser bruno
sudo adduser carla
sudo adduser visitante
sudo adduser adriasilva

tail -n 5 /etc/passwd
```

Durante a execução de cada `adduser`, foram definidas as senhas indicadas no enunciado:

- `ana`: `ana2026`
- `bruno`: `bruno2026`
- `carla`: `carla2026`
- `visitante`: `visitante2026`
- `adriasilva`: `adriasilva2026`

**Interpretação:** o comando `adduser` cria as contas e solicita a definição de suas senhas. O comando `tail -n 5 /etc/passwd` mostra as cinco últimas entradas do arquivo de cadastro de usuários, permitindo conferir a criação das contas.

**Prints:**

![Q4 - Criação do usuário pessoal](prints/q4_adduser.png)

![Q4 - Contas cadastradas](prints/q4_usuarios.png)

---

## QUESTÃO 5 — Grupos das Equipes

**Comandos executados:**

```bash
sudo groupadd equipe-web
sudo groupadd equipe-mobile

sudo usermod -aG equipe-web ana
sudo usermod -aG equipe-web bruno
sudo usermod -aG equipe-mobile carla
sudo usermod -aG equipe-web,equipe-mobile adriasilva

id ana
id carla
id visitante
id adriasilva

getent group equipe-web equipe-mobile
```

**Interpretação:** foram criados os grupos `equipe-web` e `equipe-mobile`. Ana e Bruno pertencem à equipe web, Carla pertence à equipe mobile e `adriasilva`, como coordenador, participa dos dois grupos. O usuário `visitante` permanece sem participação nesses grupos. Os comandos `id` e `getent group` permitem conferir as associações.

**Print:**

![Q5 - Grupos e associações](prints/q5_grupos.png)

---

## QUESTÃO 6 — Estrutura de Diretórios (FHS) e Pastas do Evento

**Comandos executados:**

```bash
cd /
ls
ls -ld /bin /sbin

sudo mkdir -p /srv/hackathon/web/codigo /srv/hackathon/mobile/telas

cd /srv/hackathon
ls -R
```

**Interpretação:** o comando `ls` apresenta os diretórios existentes na raiz do sistema. O comando `ls -ld /bin /sbin` permite verificar os próprios diretórios e identificar se são links simbólicos. A estrutura do Hackathon foi criada em `/srv`, diretório destinado a dados de serviços oferecidos pelo sistema. O comando `ls -R` mostra recursivamente as pastas e subpastas criadas.

**Prints:**

![Q6 - Estrutura da raiz e links](prints/q6_fhs.png)

![Q6 - Árvore de diretórios do evento](prints/q6_mkdir_ls_r.png)

---

## QUESTÃO 7 — Donos e Permissões das Pastas

**Verificar as permissões iniciais:**

```bash
ls -ld /srv/hackathon/web /srv/hackathon/mobile
```

**Alterar proprietários, grupos e permissões:**

```bash
sudo chown -R administrador:equipe-web /srv/hackathon/web
sudo chown -R administrador:equipe-mobile /srv/hackathon/mobile

sudo chmod -R 770 /srv/hackathon/web
sudo chmod -R 770 /srv/hackathon/mobile

ls -ld /srv/hackathon/web /srv/hackathon/mobile
```

**Criar o arquivo README e configurar suas permissões:**

```bash
sudo touch /srv/hackathon/web/codigo/README.txt
sudo chown administrador:equipe-web /srv/hackathon/web/codigo/README.txt
sudo chmod 660 /srv/hackathon/web/codigo/README.txt

ls -l /srv/hackathon/web/codigo/README.txt
```

**Interpretação:** o `chown -R` altera o proprietário e o grupo de forma recursiva, incluindo os itens existentes dentro das pastas. A permissão numérica `770` concede leitura, escrita e execução ao dono e ao grupo, sem conceder acesso aos demais usuários. No arquivo `README.txt`, a permissão `660` concede leitura e escrita ao dono e ao grupo, sem permissões para outros usuários.

**Prints:**

![Q7 - Permissões antes e depois](prints/q7_antes_depois.png)

![Q7 - Permissões do README](prints/q7_readme_660.png)

---

## QUESTÃO 8 — Ficha de Inscrição de Cada Participante (`su -`)

### Fichas dos participantes

Como administrador, entrar em cada conta com `su -`, criar `inscricao.txt` na pasta pessoal usando `nano`, conferir com `cat` e retornar à conta anterior com `exit`.

**Ana:**

```bash
su - ana
nano ~/inscricao.txt
cat ~/inscricao.txt
pwd
exit
```

Conteúdo de `/home/ana/inscricao.txt`:

```json
{
    "participante": "ANA",
    "equipe": "equipe-web",
    "linguagem": "JavaScript"
}
```

**Bruno:**

```bash
su - bruno
nano ~/inscricao.txt
cat ~/inscricao.txt
pwd
exit
```

Conteúdo de `/home/bruno/inscricao.txt`:

```json
{
    "participante": "BRUNO",
    "equipe": "equipe-web",
    "linguagem": "PHP"
}
```

**Carla:**

```bash
su - carla
nano ~/inscricao.txt
cat ~/inscricao.txt
pwd
exit
```

Conteúdo de `/home/carla/inscricao.txt`:

```json
{
    "participante": "CARLA",
    "equipe": "equipe-mobile",
    "linguagem": "Kotlin"
}
```

**Adria:**

```bash
su - adriasilva
nano ~/inscricao.txt
cat ~/inscricao.txt
pwd
exit
```

Conteúdo de `/home/adriasilva/inscricao.txt`:

```json
{
    "participante": "ADRIA TAVARES DA SILVA",
    "equipe": "coordenacao",
    "linguagem": "TypeScript"
}
```

### Diferença entre `su` e `su -`

Como `administrador`, executar:

```bash
cd /srv/hackathon

su adriasilva
pwd
exit

su - adriasilva
pwd
exit
```

**Interpretação:** `su ana` troca o usuário, mas preserva o ambiente e o diretório de trabalho da sessão anterior. Já `su - ana` inicia uma sessão de login, carregando o ambiente do usuário e direcionando o terminal para seu diretório pessoal, `/home/ana`. Por isso, os comandos `pwd` apresentam diretórios diferentes.

**Prints:**

![Q8 - Ficha do usuário pessoal](prints/q8_inscricao.png)

![Q8 - Diferença entre su e su -](prints/q8_su_x_su_hifen.png)

---

## QUESTÃO 9 — Testes de Isolamento entre as Equipes

### Teste A — Ana acessa a pasta web

```bash
su - ana
cd /srv/hackathon/web
nano codigo/README.txt
```

Acrescentar a linha:

```text
Revisado por Ana
```

Salvar com `Ctrl + O`, confirmar com `Enter`, sair com `Ctrl + X` e conferir:

```bash
cat codigo/README.txt
exit
```

**Resultado esperado:** acesso permitido. Ana pertence ao grupo `equipe-web`, que possui permissão de leitura, escrita e execução na pasta e no arquivo.

![Q9 - Teste A](prints/q9_teste_a.png)

### Teste B — Ana tenta acessar a pasta mobile

```bash
su - ana
cd /srv/hackathon/mobile
exit
```

**Resultado esperado:** `Permission denied`. Ana não pertence ao grupo `equipe-mobile` e não possui permissões de acesso como outros usuários.

![Q9 - Teste B](prints/q9_teste_b.png)

### Teste C — Visitante tenta acessar as duas equipes

```bash
su - visitante
cd /srv/hackathon/web
cd /srv/hackathon/mobile
exit
```

**Resultado esperado:** `Permission denied` nas duas tentativas. O usuário `visitante` não pertence a nenhum dos grupos das equipes e as pastas não concedem acesso aos demais usuários.

![Q9 - Teste C](prints/q9_teste_c.png)

### Teste D — Coordenador acessa as duas equipes

```bash
su - adriasilva

cd /srv/hackathon/web
ls
cd /srv/hackathon/mobile
ls

exit
```

**Resultado esperado:** acesso permitido às duas pastas. O usuário `adriasilva` pertence aos grupos `equipe-web` e `equipe-mobile`, que possuem permissões sobre seus respectivos diretórios.

![Q9 - Teste D](prints/q9_teste_d.png)

---

## QUESTÃO 10 — Lista de Inscritos, Permissões do Arquivo e Filtros de Linhas

### Consultar as fichas individuais

Como `administrador`, executar:

```bash
sudo cat /home/ana/inscricao.txt
sudo cat /home/bruno/inscricao.txt
sudo cat /home/carla/inscricao.txt
sudo cat /home/adriasilva/inscricao.txt
```

![Q10 - Consulta das fichas](prints/q10_fichas.png)

### Criar a lista geral

```bash
nano /srv/hackathon/web/inscritos.txt
```

Conteúdo de `inscritos.txt`:

```text
LISTA DE INSCRITOS - HACKATHON IFAL 2026
Gerada por: ADRIA TAVARES DA SILVA - Data: 23/11/2026
==========================================
ANA - equipe-web - JavaScript
BRUNO - equipe-web - PHP
CARLA - equipe-mobile - Kotlin
ADRIA TAVARES DA SILVA - coordenacao - TypeScript
```

![Q10 - Arquivo no nano](prints/q10_nano.png)

### Exibir o conteúdo e aplicar filtros

```bash
cat /srv/hackathon/web/inscritos.txt

head -n 3 /srv/hackathon/web/inscritos.txt

tail -n 2 /srv/hackathon/web/inscritos.txt
```

**Interpretação:** `cat` exibe o conteúdo completo do arquivo. `head -n 3` apresenta somente as três primeiras linhas, correspondentes ao cabeçalho. `tail -n 2` apresenta somente as duas últimas linhas, correspondentes aos dois últimos inscritos.

![Q10 - Cat, head e tail](prints/q10_head_tail.png)

### Configurar as permissões do arquivo

**Antes da alteração:**

```bash
ls -l /srv/hackathon/web/inscritos.txt
```

**Alterar proprietário, grupo e permissões:**

```bash
sudo chown administrador:equipe-web /srv/hackathon/web/inscritos.txt
sudo chmod 660 /srv/hackathon/web/inscritos.txt
```

**Depois da alteração:**

```bash
ls -l /srv/hackathon/web/inscritos.txt
```

**Interpretação:** o arquivo passa a pertencer ao usuário `administrador` e ao grupo `equipe-web`. A permissão `660` concede leitura e escrita ao proprietário e aos integrantes do grupo, mas não concede acesso aos demais usuários.

![Q10 - Permissões antes e depois](prints/q10_permissoes.png)

### Testar o acesso de Bruno e Carla

**Bruno:**

```bash
su - bruno
cat /srv/hackathon/web/inscritos.txt
exit
```

**Resultado esperado:** leitura permitida, pois Bruno pertence ao grupo `equipe-web`, que possui permissão de leitura no arquivo e de travessia no diretório.

**Carla:**

```bash
su - carla
cat /srv/hackathon/web/inscritos.txt
exit
```

**Resultado esperado:** `Permission denied`, pois Carla pertence ao grupo `equipe-mobile`, não ao grupo `equipe-web`, e os demais usuários não possuem permissão de leitura no arquivo.

![Q10 - Testes de acesso de Bruno e Carla](prints/q10_teste_bruno_carla.png)

---

## Conferência final

Antes de entregar, verificar:

- [ ] O link do repositório GitHub foi inserido na identificação.
- [ ] O usuário pessoal `adriasilva` foi criado e está nos dois grupos.
- [ ] Os valores reais da interface, do IP e do MAC foram conferidos na Questão 2.
- [ ] Todos os comandos foram executados na própria VM.
- [ ] Todos os prints foram capturados na própria VM e salvos na pasta `prints/`.
- [ ] Os nomes dos arquivos de imagem correspondem aos caminhos usados neste Markdown.
- [ ] As saídas reais foram conferidas e correspondem às interpretações.
- [ ] O arquivo `Avaliacao2.md` e a pasta `prints/` foram enviados ao repositório.

**Fim da Avaliação.**
