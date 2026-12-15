# TryHackMe | Overheard at Breakfast

> Primeira sala de segurança que resolvi sozinho, passo a passo, no terminal Linux.

| | |
|---|---|
| **Plataforma** | [TryHackMe](https://tryhackme.com) |
| **Sala** | Overheard at Breakfast (evento Hacker Holidays) |
| **Dificuldade** | Fácil |
| **Categoria** | OSINT (inteligência de fontes abertas) |
| **Data** | 14/12/2026 |
| **Autor** | Cléber Virgulino dos Santos ([@Santos-Cleber](https://github.com/Santos-Cleber)) |

---

## 1. O desafio em uma frase

Recebi o print de uma conversa entre dois hóspedes de um hotel fictício e precisei descobrir, só com o que estava escrito ali, uma conta escondida de uma das pessoas.

Pensei nisso como um detetive: ele não arromba a porta, ele lê o que a pessoa deixou em cima da mesa.

## 2. Ferramentas usadas

| Ferramenta | Para que usei |
|---|---|
| Terminal Linux | Organizar arquivos e rodar os comandos |
| `unzip`, `ls`, `find`, `file` | Extrair e localizar o arquivo da sala |
| `md5sum` | Gerar o hash do e-mail encontrado |
| `base64 -d` | Decodificar o código final |
| Navegador | Abrir o perfil público encontrado |

## 3. Passo a passo

| # | O que fiz | Técnica |
|---|---|---|
| 1 | Baixei o arquivo da sala e extraí o conteúdo | Organização e linha de comando |
| 2 | Li a conversa inteira, duas vezes, devagar | Leitura atenta (OSINT) |
| 3 | Montei uma tabela com as pistas encontradas | Extração de pistas |
| 4 | Liguei as pistas: um e-mail e uma ferramenta gratuita de perfil que "começava com G" | Raciocínio dedutivo |
| 5 | Gerei o hash do e-mail e montei o endereço do perfil público | Hash |
| 6 | Li o perfil e identifiquei um código em Base64 | Reconhecimento de padrão |
| 7 | Decodifiquei o código no terminal e obtive a flag | Codificação x criptografia |

### Tabela de pistas que montei

| Tipo de pista | O que encontrei |
|---|---|
| Alvo | Um hóspede que dizia não usar mais rede social |
| E-mail | Um endereço de contato citado na conversa |
| Ferramenta | Serviço gratuito para subir perfil e ligar outras contas, com nome começando com "G" |
| Detalhe importante | Ele disse que "apagou tudo", mas o perfil continuava público |

### Comandos principais

```bash
# achar o arquivo que eu tinha baixado
find ~ -iname "*breakfast*" 2>/dev/null

# extrair e conferir o tipo do arquivo
cd ~/hacker/tryhackme
unzip overheard-at-breakfast-*.zip
file conversation.png

# gerar o hash do e-mail (o -n evita o "enter" no final, que mudaria o resultado)
echo -n "email@exemplo.com" | md5sum

# decodificar o código final
echo -n "CODIGO_EM_BASE64" | base64 -d; echo
```

> Por respeito às regras da plataforma, não publico a flag nem o código final. O que importa aqui é o método.

## 4. O que deu errado no caminho

| Problema | Causa | Como resolvi |
|---|---|---|
| `unzip` dizia que o arquivo não existia | O terminal estava em outra pasta, e o arquivo estava em `~/hacker/tryhackme` | Usei `find` para localizar o arquivo e `cd` para entrar na pasta certa |
| Hash que não bate | Esquecer o `-n` no `echo` muda o texto e gera outro hash | Aprendi a sempre usar `echo -n` |
| Texto da conversa em inglês | Ainda estou aprendendo o idioma | Traduzi o texto linha por linha e montei a tabela de pistas em português |

## 5. O que aprendi

| Conceito | O que entendi |
|---|---|
| **OSINT** | Muita informação sensível está à vista de todos, e um atacante começa lendo |
| **Engenharia social** | A pessoa entrega as pistas na própria conversa, sem perceber |
| **Hash** | É uma impressão digital sem volta. Serve para identificar, mas não é segredo |
| **Base64** | É só codificação: disfarça, mas qualquer um desfaz. Não protege nada |
| **Pegada digital** | Apagar o conteúdo não apaga o rastro se o e-mail continua ligado a um perfil público |

## 6. Como evitar o problema (visão de quem desenvolve)

- Não guardar dado sensível só em Base64.
- Não tratar o hash de um e-mail como se fosse informação privada.
- Revisar e remover perfis e contas antigas ligadas a e-mails pessoais.
- Pensar no que um serviço público expõe antes de publicar qualquer dado.

## 7. Ética

Todo o trabalho foi feito dentro do ambiente de laboratório da TryHackMe, que é um espaço autorizado para treino. Não apliquei nenhuma dessas técnicas em pessoas ou sistemas reais.

## 8. Próximos passos

- [ ] Trilha **Pre Security** (TryHackMe)
- [ ] Curso **Introdução à Cibersegurança** (Cisco Networking Academy)
- [ ] Laboratórios de segurança web da **PortSwigger Academy**
- [ ] Documentar cada sala nova neste repositório
