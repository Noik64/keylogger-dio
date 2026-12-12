# keylogger-dio# Projeto Prático: Simulação e Estudo de Malwares com Python

## 1. Introdução

Os malwares são programas desenvolvidos para executar ações maliciosas em computadores, podendo roubar informações, danificar arquivos, monitorar atividades ou impedir o acesso a determinados dados.

Neste projeto, foram estudados dois tipos de malware: o **Ransomware** e o **Keylogger**. O objetivo é compreender como essas ameaças funcionam por meio de simulações em Python, utilizando um ambiente controlado e exclusivamente educacional.

Além de estudar o funcionamento dessas ameaças, o projeto busca identificar seus possíveis impactos e apresentar métodos de prevenção e defesa contra ataques cibernéticos.

## 2. Objetivos do Projeto

- Compreender o funcionamento de um Ransomware.
- Estudar como um Keylogger captura informações digitadas.
- Conhecer recursos da linguagem Python utilizados nessas simulações.
- Identificar os riscos relacionados a esses tipos de malware.
- Apresentar medidas de prevenção e proteção contra ameaças digitais.

## 3. Ransomware Simulado

### 3.1 O que é Ransomware?

Ransomware é um tipo de malware que bloqueia o acesso aos arquivos de uma vítima, geralmente por meio de criptografia. Após realizar essa ação, os criminosos exigem um pagamento, chamado de resgate, para supostamente devolver o acesso aos dados.

Esse tipo de ameaça pode causar prejuízos financeiros e perda de informações pessoais ou profissionais.

### 3.2 Funcionamento da Simulação

A simulação de Ransomware consiste em reproduzir, de maneira controlada, algumas características desse tipo de ameaça.

O processo estudado envolve:

1. Criação de arquivos fictícios para teste.
2. Seleção dos arquivos dentro de uma pasta específica.
3. Criptografia dos arquivos de teste.
4. Exibição de uma mensagem simulando uma solicitação de resgate.
5. Descriptografia dos arquivos para recuperar o conteúdo original.

A simulação utiliza exclusivamente arquivos criados para o projeto, sem afetar documentos pessoais ou arquivos do sistema operacional.

### 3.3 Objetivo da Simulação

Demonstrar como a criptografia pode ser utilizada para impedir temporariamente o acesso aos arquivos e compreender por que o ransomware representa uma ameaça à segurança da informação.

## 4. Keylogger Simulado

### 4.1 O que é Keylogger?

Keylogger é um tipo de malware ou ferramenta de monitoramento capaz de registrar as teclas digitadas por um usuário.

Dependendo de sua implementação, pode capturar informações confidenciais, como senhas, mensagens e dados pessoais, representando um risco significativo à privacidade.

### 4.2 Funcionamento da Simulação

O estudo do Keylogger aborda o processo de captura e armazenamento de informações digitadas.

Para manter o experimento seguro, a simulação utiliza entradas de teclado fornecidas voluntariamente pelo usuário, registradas em um arquivo de texto local.

O funcionamento estudado envolve:

1. Recebimento de entradas de teclado em um ambiente de teste.
2. Registro das informações digitadas.
3. Armazenamento dos registros em um arquivo `.txt`.
4. Análise dos dados armazenados.

Também foram estudados conceitos relacionados à execução em segundo plano e ao envio de informações pela internet, identificando como esses recursos podem ser utilizados indevidamente para espionagem e roubo de dados. Não são realizadas ocultação de processos, captura clandestina ou transmissão de informações pessoais.

### 4.3 Objetivo da Simulação

Compreender como informações digitadas podem ser registradas e utilizadas indevidamente, destacando a importância da privacidade e da segurança dos dados.

## 5. Tecnologias e Ferramentas Utilizadas

Para o desenvolvimento e estudo do projeto, foram considerados os seguintes recursos:

- **Python:** linguagem de programação utilizada nas simulações.
- **Arquivos TXT:** utilizados para armazenar dados fictícios e registros de teste.
- **Bibliotecas Python:** recursos para manipulação de arquivos e operações de criptografia.
- **Ambiente controlado:** utilizado para evitar qualquer impacto em arquivos ou sistemas reais.

## 6. Medidas de Prevenção e Defesa

Existem diversas maneiras de reduzir os riscos relacionados a Ransomwares e Keyloggers.

### 6.1 Antivírus

Utilizar um antivírus atualizado ajuda a identificar, bloquear e remover programas maliciosos antes que causem danos ao computador.

### 6.2 Firewall

O firewall monitora o tráfego de rede e pode bloquear conexões suspeitas ou não autorizadas, dificultando determinadas atividades maliciosas.

### 6.3 Backup

Manter cópias de segurança dos arquivos é uma das principais formas de proteção contra ransomware. Mesmo que os arquivos originais sejam comprometidos, os backups podem permitir a recuperação das informações.

### 6.4 Sandboxing

Sandboxing consiste em executar programas em um ambiente isolado, reduzindo a possibilidade de que códigos potencialmente perigosos afetem o sistema principal.

### 6.5 Conscientização do Usuário

Evitar downloads de fontes desconhecidas, não abrir anexos suspeitos e utilizar senhas fortes são atitudes importantes para diminuir os riscos de infecção.

### 6.6 Atualizações de Segurança

Manter o sistema operacional e os programas atualizados ajuda a corrigir vulnerabilidades que poderiam ser exploradas por criminosos.

## 7. Análise e Aprendizados

Com o estudo dos dois tipos de malware, foi possível compreender que ameaças digitais podem atuar de maneiras diferentes.

O Ransomware tem como principal característica impedir o acesso aos arquivos, enquanto o Keylogger busca registrar informações digitadas pelo usuário.

Apesar das diferenças, ambos representam riscos à segurança da informação, principalmente em relação à confidencialidade, integridade e disponibilidade dos dados.

As simulações também demonstram como conhecimentos de programação podem ser utilizados tanto para desenvolver ferramentas quanto para compreender e combater ameaças digitais.

## 8. Conclusão

O desenvolvimento deste projeto proporcionou uma melhor compreensão sobre o funcionamento de dois tipos importantes de malware: Ransomware e Keylogger.

Por meio do estudo e das simulações controladas, foi possível conhecer conceitos de criptografia, manipulação de arquivos, captura de entradas e armazenamento de informações.

Além disso, o projeto demonstrou a importância de medidas preventivas, como antivírus, firewall, backups, atualizações e ambientes isolados.

Conclui-se que conhecer o funcionamento das ameaças digitais é fundamental para desenvolver uma postura mais consciente e segura no uso da tecnologia, contribuindo para a proteção de informações pessoais e profissionais.

## 9. Referências

- Python Software Foundation — Documentação oficial do Python: https://docs.python.org/3/
- OWASP Foundation — Materiais sobre segurança da informação: https://owasp.org/
- CISA — Cybersecurity and Infrastructure Security Agency: https://www.cisa.gov/
- CERT.br — Cartilha de Segurança para Internet: https://cartilha.cert.br/
