# `~/iem` — kit de instalação do IEM Pro (Siemens Industrial Edge Management)

> Este arquivo é o **roteador** do projeto, versionado: diz o que ler antes de agir e
> quais regras valem aqui. O conteúdo está na [`kb/`](kb/README.md), montada lendo os
> 26 arquivos desta pasta. Preferência pessoal vai no seu `CLAUDE.md`, que fica fora do
> git e começa com `@AGENTS.md`.

## O projeto em cinco linhas

Não é projeto de cliente: é a **caixa de ferramentas pessoal do Hugo para levantar
um IEM Pro do zero** sobre k3s numa VM Ubuntu — README com o passo a passo,
gerador de certificados, DNS local (Pi-hole), o CLI `ieprovision` e o arquivo de
ativação do IEHUB. Clone de `mk-digital-solutions/iem`, 13 commits, todos do Hugo.
Sem escopo comercial, sem horas, sem cliente.

> ### 🕐 A substância desta pasta é de **agosto de 2025** — 13 meses atrás
> Certificados, token de ativação e 20 dos 26 arquivos são de **18-19/08/2025**
> (três evidências independentes em [kb/00 §2](kb/00-visao-geral.md)). Só o
> `README.md` foi tocado depois, em 27/07/2026, para ganhar a seção de recuperação
> de senha. **O binário `ieprovision` daqui é 1.0.23, de abril/2024 — há um 1.0.41
> de maio/2026 em `~/ieprovision/`.** A plataforma IE muda rápido: trate o
> procedimento como ponto de partida verificável, não como verdade corrente.

---

## Decisões do projeto

- Rastreabilidade: sem rastreador.
- Commit local pelo assistente, por unidade conferida, sem pedir a cada vez: sim.
  Push e merge sempre com autorização.
- Branch de trabalho `dev-<nome>`, de volta à `main` em até uma semana.

---

## Roteador — o que ler antes de agir

| se a tarefa é… | leia primeiro | e provavelmente também |
|---|---|---|
| **Entender esta pasta do zero** | [kb/00-visao-geral.md](kb/00-visao-geral.md) | [kb/README.md](kb/README.md) |
| **Saber se vale usar isto ou a skill** | [kb/01-o-que-a-skill-nao-cobre.md](kb/01-o-que-a-skill-nao-cobre.md) | skill `industrial-edge` |
| Instalar um IEM novo do zero | [kb/02-instalacao-do-iem.md](kb/02-instalacao-do-iem.md) | [`README.md`](README.md) · [kb/03](kb/03-certificados-e-dns.md) |
| Gerar certificado TLS (IP, multi-IP ou FQDN) | [kb/03 §1](kb/03-certificados-e-dns.md) | [`certs-generator_IP_Ubuntu22/`](certs-generator_IP_Ubuntu22/) |
| Botar DNS local de pé / "porta 53 em uso" | [kb/03 §3](kb/03-certificados-e-dns.md) | [`dns-server/port-in-use.md`](dns-server/port-in-use.md) |
| Recuperar a senha do `iem_user` | [`README.md`](README.md) §"Recuperar a senha" | skill `industrial-edge` (mesmo texto) |
| **Consertar um IEM que já roda e parou** | skill `industrial-edge` | [kb/05 §1](kb/05-familia-e-vizinhos.md) · [`~/iem_stellantis/handover.md`](../iem_stellantis/handover.md) |
| Saber qual `ieprovision` usar | [kb/05 §2](kb/05-familia-e-vizinhos.md) | — |
| Empacotar/publicar uma **app** de Edge | skill `industrial-edge` | `~/ied-mosquitto/docker-compose.yaml` (o bom exemplo da casa) |
| Varrer `~/` sem vazar segredo | [kb/04 §6](kb/04-segredos-e-riscos.md) | — |
| Descobrir o que é um arquivo daqui | [kb/06-inventario-de-arquivos.md](kb/06-inventario-de-arquivos.md) | — |
| **Bateu numa contradição entre documentos** | [kb/08-pendencias.md](kb/08-pendencias.md) | [kb/07-indice-fontes.md](kb/07-indice-fontes.md) |

---

## Regras invioláveis

1. **Não commite `template.yaml`, `password`, `configuration-*.json` nem nada de
   `out/`.** O `template.yaml` **já está** no git com quatro senhas em texto claro
   e o `applicationSecretKey` — é um erro herdado, não um precedente. `out/myCA.key`
   é a chave da CA raiz: quem a tiver emite certificado válido para qualquer nome
   em qualquer máquina que confie nessa CA. Ver [kb/04](kb/04-segredos-e-riscos.md).

2. **Nunca rode as formas erradas de `jsonpath` no `keycloak-secret`.**
   `{data.INITIALUSER_PASSWORD}` e `{data[INITIALUSER_PASSWORD]}` **despejam o
   Secret inteiro na tela** — todos os client secrets do Keycloak mais
   `CUSTOMER_ADMIN_PASSWORD` e `INITIALADMIN_PASSWORD`. Base64 é codificação, não
   criptografia. Se a saída sair do ambiente (print, chamado, chat): rotacione e
   limpe `history` e scrollback. O aviso está no [`README.md`](README.md) e nasceu
   de um erro real.

3. **Não aplique o [`ingress.yaml`](ingress.yaml) se seguir o `README.md`.**
   São dois caminhos mutuamente exclusivos: o README **apaga o Traefik** e põe o
   Kong em `hostNetwork` na 443; o `ingress.yaml` pressupõe Traefik vivo. Os dois
   juntos disputam a porta 443. Ver [kb/02 §3b](kb/02-instalacao-do-iem.md).

4. **`global.hostname` tem que ser exatamente o CN/SAN do certificado.**
   IP se você gerou por IP, FQDN se gerou por DNS. Divergir quebra o TLS **em
   silêncio** — e os certificados que estão na pasta hoje são para
   `iem.edge.local`, não para o IP de exemplo do README.

5. **O IEM fica ligado ao IP com que foi ativado.** Mudar de IP não é escolha
   livre: keycloak issuer, portal base URL e onboarding de IED esperam aquele
   endereço. Registrado em [`~/iem_stellantis/handover.md`](../iem_stellantis/handover.md)
   depois de custar uma sessão inteira.

---

## Como não perder tempo

- **O `configuration-*.json` vale 1 hora.** O JWT `deviceValidateKey` deste
  arquivo foi emitido às 00:08 e expirou às 01:08 de 19/08/2025. Guardar o arquivo
  é inútil: **baixe um novo do IEHUB minutos antes do `install`**. Um `install`
  que falhe por token expirado se disfarça de problema de rede ou de certificado —
  cheque o `exp` primeiro. ([kb/04 §3](kb/04-segredos-e-riscos.md))

- **Não instale o `ieprovision` desta pasta.** É 1.0.23 de 22/04/2024. O bom é
  `~/ieprovision/ieprovision` (1.0.41, 20/05/2026). Confira os charts com
  `ieprovision list-charts` antes de reaproveitar os `--set` do README.

- **O nome do service do gateway muda a cada instalação.** `ie8230-gateway-proxy`
  aqui, `ie9034-gateway` na Stellantis. **Leia com `kubectl get svc -n iem`** — não
  copie de documento.

- **Kong e twin-service caem em toda mudança de IP ou de interface de rede.**
  Não é bug seu: `kubectl delete pods -n iem --all` e espere ~2-3 min. É o gotcha
  nº 1 do IEM. "connection refused" na 443 = host de pé, **nada escutando** — não é
  DNS nem firewall.

- **O nome `certs-generator_IP_Ubuntu22` engana:** os certificados que estão em
  `out/` foram gerados pelo caminho **DNS** (`gen_with_ca-DNS.sh`), para
  `iem.edge.local`.

- **Os `.crt` soltos em `certs-generator_IP_Ubuntu22/` são cópias de `out/`**,
  byte a byte — os scripts fazem `cp` para o diretório corrente no fim. Não são uma
  segunda geração.

- **O Pi-hole publica 80 e 443**, iguais ao Kong. Só não colidiram porque rodam em
  máquinas diferentes (Pi-hole no WSL, IEM na VM). No mesmo host, tire o `443:443`
  do compose do Pi-hole.

- **Ninguém documentou instalar a CA (`out/myCA.crt`) nos clientes.** É a lacuna
  mais provável de morder: sem ela o navegador reclama e o onboarding do IED pode
  falhar por TLS. ([kb/08 §2](kb/08-pendencias.md))

---

## Skills da casa que se aplicam

| skill | quando |
|---|---|
| `industrial-edge` | **Quase sempre.** Arquitetura IEHUB/IEM/IED, empacotamento IEAP, triagem de rede/DNS, recuperação de pods e imagens, licenciamento. Esta pasta só a complementa num ponto: a **instalação** de um IEM do zero, que a skill não cobre — ver [kb/01](kb/01-o-que-a-skill-nao-cobre.md) |
| `industrial-dataops` | Só quando a conversa passar do IEM para o que roda **em cima** dele: UNS, Node-RED/Flow Creator, séries temporais, dashboards |

As demais (`flowup`, `meka-brand`, `dataops-portal`, `meka-strategy`, `wanotes`)
**não se aplicam**: esta pasta não tem cliente, horas, entregável nem peça de marca.

---

## Comandos verificados nesta pasta

```bash
# qual versão do CLI é esta (rode nas duas — elas diferem)
./ieprovision version                      # 1.0.23 / 2024-04-22  ← obsoleto
~/ieprovision/ieprovision version          # 1.0.41 / 2026-05-20  ← use este
./ieprovision --help                       # activate install upgrade uninstall status
                                           # list list-charts template export/import-config cleanup

# o que os certificados da pasta realmente são
openssl x509 -in certs-generator_IP_Ubuntu22/out/myCert.crt \
  -noout -subject -issuer -dates -ext subjectAltName

# o token de ativação ainda vale? (decodifica iat/exp do JWT)
python3 -c "import json,base64,datetime as d;p=json.load(open('configuration-<id>.json'))['deviceValidateKey'].split('.')[1];p+='='*(-len(p)%4);j=json.loads(base64.urlsafe_b64decode(p));print({k:str(d.datetime.fromtimestamp(j[k],d.timezone.utc)) for k in ('iat','exp')})"

# gerar certificado novo (escolha UM caminho e mantenha o mesmo em global.hostname)
cd certs-generator_IP_Ubuntu22
./gen_with_ca-IP.sh  192.168.0.10                 # SAN = um IP
./gen_alt-IP.sh      192.168.0.10 <outro-IP>      # SAN = vários IPs
./gen_with_ca-DNS.sh iem.edge.local               # SAN = FQDN (exige DNS resolvendo)

# DNS local
cd dns-server && docker compose up -d && docker exec -it pihole pihole -a -p

# estado do git desta pasta
git status --short && git diff --stat
```

Depois do IEM instalado, os comandos de diagnóstico úteis estão na skill
`industrial-edge` e em [`~/iem_stellantis/handover.md`](../iem_stellantis/handover.md) §3.

---

## Convenções

- **Português** na KB e em documentação nova. O `README.md` já é português; o
  `handover.md` da pasta vizinha é inglês — não uniformize retroativamente.
- **Nada de segredo no git.** Para cada artefato sensível existe (ou deve existir)
  uma linha no `.gitignore`. Na dúvida: `git check-ignore -v <arquivo>`.
- **Commit sem coautoria de IA.**

---

## Commits

Conventional Commits em português: `tipo(escopo): assunto`, assunto no imperativo,
minúsculo, sem ponto final, cabeçalho até 72 caracteres; o corpo diz o porquê. Tipos:
`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`,
`revert`. Um commit por unidade lógica conferida. **Sem coautoria de IA**, nem no commit
nem no PR. Rastreabilidade conforme as decisões acima; referência incerta interrompe o
commit, nunca se inventa número. Texto completo: `referencia/agentes/regras-compartilhadas.md`
do Padrão da Casa.

Ao começar ou retomar: `git fetch`, compare com a remota e com a `main`, atualize só por
fast-forward; merge, rebase ou conflito esperam quem responde pelo projeto. Se o
`AGENTS.md` mudou, releia antes de continuar.

---

## Mantendo isto vivo

| mudou | atualize |
|---|---|
| Rodou uma instalação nova de IEM | [kb/00 §2](kb/00-visao-geral.md) (a datação) e [kb/02](kb/02-instalacao-do-iem.md) se o procedimento mudou |
| Trocou o binário `ieprovision` | [kb/05 §2](kb/05-familia-e-vizinhos.md) e o bloco de comandos acima |
| Descobriu se os `--set` do README ainda valem no 1.0.41 | [kb/08 §1 D5](kb/08-pendencias.md) vira frase afirmativa em [kb/02 §2](kb/02-instalacao-do-iem.md) |
| Gerou certificados novos | [kb/03 §2](kb/03-certificados-e-dns.md) |
| Promoveu o runbook para a skill `industrial-edge` | [kb/01](kb/01-o-que-a-skill-nao-cobre.md) inteiro — a resposta da pergunta muda |
| O problema da Stellantis foi resolvido | [kb/08 §4](kb/08-pendencias.md), e considere apendar a lição à skill |

**Uma pendência resolvida sai de [kb/08](kb/08-pendencias.md) e vira frase
afirmativa no arquivo que trata do assunto.**
