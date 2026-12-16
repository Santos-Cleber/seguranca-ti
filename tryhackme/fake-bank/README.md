# TryHackMe | Fake Bank

> Segunda sala de segurança que resolvi, explorando falha de controle de acesso em um banco fictício.

| | |
|---|---|
| **Plataforma** | [TryHackMe](https://tryhackme.com) |
| **Sala** | Fake Bank |
| **Dificuldade** | Fácil |
| **Categoria** | Web Exploitation (enumeração de diretórios e controle de acesso) |
| **Data** | 15/12/2026 |
| **Autor** | Cléber Virgulino dos Santos ([@Santos-Cleber](https://github.com/Santos-Cleber)) |

---

## 1. O desafio em uma frase

Recebi acesso a um site fictício de banco (FakeBank) com saldo negativo e precisei encontrar uma página escondida, não listada em nenhum menu, que permitisse adicionar saldo à conta.

Pensei nisso como um prédio: a porta da frente está trancada, mas pode existir uma porta dos fundos que ninguém lembrou de trancar.

## 2. Ferramentas usadas

| Ferramenta | Para que usei |
|---|---|
| Terminal (AttackBox do TryHackMe) | Rodar as ferramentas de ataque |
| `dirb` | Buscar páginas/diretórios escondidos no site |
| Navegador (área de trabalho simulada) | Acessar o painel escondido e confirmar o resultado |

## 3. Passo a passo

| # | O que fiz | Técnica |
|---|---|---|
| 1 | Abri o site fakebank.thm e identifiquei o número da conta e o saldo negativo | Reconhecimento inicial |
| 2 | Abri o terminal real da AttackBox (diferente de uma caixa de terminal decorativa que não executava comandos) | Identificação de ambiente |
| 3 | Rodei o `dirb` contra o domínio do site | Brute-force de diretórios |
| 4 | Encontrei duas páginas escondidas: `/images` e `/bank-transfer` | Enumeração |
| 5 | Acessei `/bank-transfer` diretamente pela URL | Exploração de falta de controle de acesso |
| 6 | Preenchi número da conta e valor do depósito | Manipulação de dados |
| 7 | Voltei à página da conta e confirmei saldo positivo | Validação do resultado |

### Comando principal

```bash
dirb http://fakebank.thm
```

Resultado:

```
+ http://fakebank.thm/bank-transfer (CODE:200|SIZE:4663)
+ http://fakebank.thm/images (CODE:301|SIZE:179)
```

> Por respeito às regras da plataforma, não publico a flag/texto final. O que importa aqui é o método.

## 4. O que deu errado no caminho

| Problema | Causa | Como resolvi |
|---|---|---|
| `gobuster` não instalado na minha máquina local | Minha distro (Debian customizado) não vem com ferramentas de pentest por padrão | Instalei via `sudo apt install gobuster dirb` |
| Caminho da wordlist diferente do Kali | No pacote Debian, a wordlist fica em `/usr/share/dirb/wordlists/`, não em `/usr/share/wordlists/dirb/` | Usei `dpkg -L dirb` para descobrir o caminho real |
| `ping` e `curl` não alcançavam o domínio `.thm` | Eu estava tentando atacar da minha máquina local, mas o alvo só existe na rede interna da AttackBox do navegador | Troquei para o terminal real dentro da AttackBox |
| Terminal "Unknown command" até para `ls` | Era uma caixa de terminal decorativa na página da tarefa, não um terminal de verdade | Encontrei o botão verde correto que abre o terminal real |

## 5. O que aprendi

| Conceito | O que entendi |
|---|---|
| **Enumeração de diretórios** | Nem toda página de um site aparece no menu; `dirb`/`gobuster` testam nomes comuns para achar o que está "escondido" |
| **Controle de acesso quebrado (IDOR / falta de autenticação)** | Uma função sensível (transferência bancária) ficou acessível só por conhecer a URL, sem checar permissão |
| **AttackBox vs. máquina local** | Em salas com "área de trabalho simulada", o ataque precisa ser feito de dentro do ambiente do navegador, não da minha máquina |
| **Diferenças entre distros** | Pacotes e caminhos de arquivo mudam entre Kali e Debian puro; usar `dpkg -L` ajuda a descobrir onde as coisas foram instaladas |

## 6. Como evitar o problema (visão de quem desenvolve)

- Nunca confiar que uma página está "protegida" só porque não tem link visível no menu.
- Toda rota que altera dados sensíveis (saldo, saque, transferência) precisa checar autenticação e autorização no servidor, não só esconder a URL.
- Rodar ferramentas de enumeração (`dirb`/`gobuster`) no próprio sistema antes de publicar, para achar essas rotas esquecidas.

## 7. Ética

Todo o trabalho foi feito dentro do ambiente de laboratório da TryHackMe, que é um espaço autorizado para treino. Não apliquei nenhuma dessas técnicas em pessoas ou sistemas reais.

## 8. Próximos passos

- [ ] Trilha **Pre Security** (TryHackMe)
- [ ] Curso **Introdução à Cibersegurança** (Cisco Networking Academy)
- [ ] Laboratórios de segurança web da **PortSwigger Academy**
- [ ] Documentar cada sala nova neste repositório
