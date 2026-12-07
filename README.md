# 🛡️ Simulação de Malwares em Python e Estratégias de Defesa Cibernética

> ⚠️ **AVISO ÉTICO E LEGAL (DISCLAIMER):**  
> Este projeto foi desenvolvido **exclusivamente para fins educacionais**, como parte de um desafio prático de Segurança da Informação. Todos os scripts, testes e simulações foram executados em um **ambiente controlado, isolado e autorizado**. O uso das técnicas aqui demonstradas fora de ambientes de estudo e sem autorização explícita é ilegal e antiético.

---

## 📋 Sobre o Projeto

Este repositório documenta a implementação prática e a análise defensiva de dois vetores clássicos de ameaças cibernéticas — **Ransomware** e **Keylogger** — desenvolvidos em **Python**. 

O objetivo principal não é apenas compreender como esses códigos operam internamente (criptografia de arquivos, captura de eventos de teclado e exfiltração de dados), mas sim **identificar como exploram brechas técnicas e humanas** para estruturar medidas eficazes de prevenção, detecção e resposta a incidentes.

### 🎯 Objetivos de Aprendizagem Alcançados
- Compreensão do ciclo de execução de **Ransomwares** (geração de chave, criptografia simétrica, nota de resgate e descriptografia) e **Keyloggers** (monitoramento de entrada, persistência/furtividade e envio remoto).
- Identificação de vulnerabilidades operacionais e engenharia social associadas à infecção inicial.
- Desenvolvimento de scripts de simulação controlada utilizando Python.
- Documentação de contramedidas defensivas em camadas (EDR/Antivírus, Firewall, Sandboxing, Backups e Conscientização).

---

## 🗂️ Estrutura do Repositório

A organização do projeto segue a arquitetura abaixo:

```text
ProjetoFinal_R1/
├── ImagensProjetos/          # Capturas de tela demonstrando a execução e os resultados dos testes
├── KEYLOGGER/                # Scripts e arquivos referentes à simulação de captura de teclas
│   └── ...                   # Código do keylogger e arquivo .txt de log gerado nos testes
├── MALWARE/                  # Scripts e artefatos referentes à simulação de ransomware
│   ├── test_files/           # Diretório isolado contendo arquivos fictícios para teste
│   ├── chave.key             # Chave criptográfica gerada em ambiente de teste para recuperação
│   ├── descriptografar.py    # Script responsável por reverter a criptografia dos arquivos de teste
│   ├── LEIA ISSO.txt         # Mensagem simulada de "resgate" gerada após a criptografia
│   └── ransoware.py          # Script principal que executa a criptografia simulada
└── README.md                 # Documentação completa do projeto e reflexão sobre defesa
```

---

## ⚙️ Funcionamento dos Experimentos

### 1. Ransomware Simulado (`MALWARE/`)
A simulação demonstra o impacto da indisponibilidade de dados por meio de criptografia aplicada a um diretório restrito (`test_files/`):

1. **Preparação do Ambiente:** Criação de arquivos de teste inofensivos dentro da pasta `MALWARE/test_files/` para evitar qualquer impacto no sistema operacional hospedeiro.
2. **Geração de Chave e Criptografia (`ransoware.py`):** O script gera/carrega uma chave criptográfica (`chave.key`), percorre exclusivamente os arquivos-alvo em `test_files/`, cifra seu conteúdo e cria o arquivo `LEIA ISSO.txt` simulando o aviso de resgate.
3. **Recuperação (`descriptografar.py`):** Utilizando a chave armazenada em `chave.key`, o script reverte o processo e restaura a integridade original dos arquivos de teste.

> 💡 **Nota de Segurança:** Em um ataque real, a chave de descriptografia jamais ficaria acessível localmente na máquina da vítima (sendo enviada a um servidor de Comando e Controle - C2 ou protegida por criptografia assimétrica). Aqui, `chave.key` é mantida localmente apenas para validar o ciclo completo de cifra e decifra.

---

### 2. Keylogger Simulado (`KEYLOGGER/`)
A simulação demonstra como entradas de teclado podem ser interceptadas e exfiltradas silenciosamente:

1. **Captura de Teclas:** Monitoramento de eventos de teclado em tempo real e registro estruturado em um arquivo `.txt` local.
2. **Furtividade:** Execução em segundo plano sem janela de console visível (ex.: extensão `.pyw` ou execução silenciosa), reduzindo indícios visuais para o usuário.
3. **Exfiltração Automatizada:** Rotina configurada para envio periódico dos registros capturados via protocolo SMTP (e-mail).

> 🔒 **Boas Práticas com Credenciais:** Nenhum e-mail ou senha real está exposto neste repositório. Para reproduzir o envio automático em ambiente de laboratório, utilize variáveis de ambiente ou senhas de aplicativo temporárias.

---

## 📸 Evidências e Capturas de Tela

As capturas de tela que ilustram o antes e o depois da criptografia, a nota de resgate (`LEIA ISSO.txt`), a captura de teclas e o recebimento dos logs estão armazenadas na pasta:

📁 [`./ImagensProjetos`](./ImagensProjetos)

*(Caso deseje exibir imagens diretamente aqui, adicione os nomes dos arquivos nas tags abaixo, por exemplo:)*
```markdown
![Execução do Ransomware](ImagensProjetos/exemplo_ransomware.png)
![Execução do Keylogger](ImagensProjetos/exemplo_keylogger.png)
```

---

## 🛡️ Reflexão sobre Defesa e Prevenção

A construção desses simuladores evidencia que ataques bem-sucedidos raramente dependem apenas de falhas técnicas complexas — eles combinam **execução de código não confiável** com **brechas humanas e ausência de monitoramento**. Abaixo estão os pilares essenciais de defesa:

### 1. Antivírus e EDR (Endpoint Detection and Response)
* **Detecção Comportamental e Heurística:** Soluções modernas não dependem apenas de assinaturas de hash. Um processo desconhecido tentando abrir, modificar em massa e renomear dezenas de arquivos em segundos (comportamento típico de ransomware) ou instalando *hooks* globais de teclado (comportamento de keylogger) dispara alertas imediatos e bloqueio automático.
* **Controle de Execução (AppLocker / WDAC):** Restringir a execução de interpretadores ou scripts não assinados a partir de diretórios comuns de usuários (como `Downloads` ou `Temp`).

### 2. Firewall e Monitoramento de Rede
* **Bloqueio de Exfiltração:** Regras de firewall de saída (*egress filtering*) impedem que estações de trabalho comuns iniciem conexões SMTP diretas (`portas 25, 465, 587`) ou comuniquem-se com servidores externos desconhecidos.
* **Inspeção de Tráfego e DNS:** Detecção de padrões periódicos de envio de dados (*beaconing*) característicos de keyloggers e malwares de espionagem.

### 3. Sandboxing e Isolamento
* **Análise Segura:** Anexos suspeitos e executáveis desconhecidos devem ser detonados em ambientes isolados (*sandboxes*) antes de chegarem ao usuário final, permitindo observar alterações em arquivos, registro e rede sem risco à infraestrutura real.
* **Segmentação de Rede e Privilégio Mínimo:** Limitar permissões de administrador local impede que um malware comprometendo uma conta de usuário escale privilégios ou se propague lateralmente pela rede.

### 4. Estratégia de Backup (Regra 3-2-1)
* **Resiliência contra Ransomware:** A defesa definitiva contra extorsão por sequestro de dados é manter **3 cópias** dos dados, em **2 mídias diferentes**, com pelo menos **1 cópia offline ou imutável** (protegida contra alteração/exclusão mesmo por administradores).

### 5. Conscientização do Usuário (Fator Humano)
* **Treinamento Contínuo:** Como a maioria das infecções começa via *phishing*, anexos maliciosos ou downloads falsos, capacitar colaboradores para reconhecer urgências artificiais, remetentes suspeitos e extensões perigosas é a primeira linha de defesa.
* **Autenticação Multifator (MFA) e Gerenciadores de Senhas:** Mesmo que um keylogger capture credenciais digitadas, o uso de MFA (especialmente chaves físicas/FIDO2) e o preenchimento automático via gerenciador de senhas reduzem drasticamente o impacto do comprometimento.

---

## 📚 Conclusão e Aprendizados

Implementar essas simulações na prática reforçou a importância da **Defesa em Profundidade (*Defense in Depth*)**. Nenhuma camada isolada é infalível, mas a combinação entre **usuários treinados, restrição de privilégios, monitoramento comportamental de endpoints, controle de tráfego de saída e backups imutáveis** torna o ambiente altamente resiliente contra ameaças reais.

---
