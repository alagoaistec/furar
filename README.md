<div align="center">

# 🔐 FURAR.PT

### Plataforma de Análise de Segurança e Enumeração de Redes
### *Advanced Security Analysis & Network Enumeration Platform*

[![Website](https://img.shields.io/badge/Website-furar.pt-1e3a8a?style=for-the-badge&logo=googlechrome&logoColor=white)](https://furar.pt)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0+-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production_Ready-brightgreen.svg?style=for-the-badge)]()

**Projeto Final de Curso** · CTESP Cibersegurança · ISTEC
*Desenvolvido por Francisco Alagoa*

**🌐 Disponível em [furar.pt](https://furar.pt)**

---

[🌍 Aceder à Plataforma](https://furar.pt) • [🎯 Funcionalidades](#-funcionalidades) • [🏗️ Tecnologia](#️-tecnologia) • [🔒 Segurança](#-segurança) • [👨‍💻 Autor](#-autor)

</div>

---

## 📋 Sobre o Projeto

**FURAR.PT** é uma plataforma web para análise de segurança cibernética, reconhecimento de infraestruturas e testes de penetração. Nasceu como projeto final do curso CTESP em Cibersegurança no **ISTEC** e reúne, numa única interface moderna e intuitiva, várias ferramentas profissionais de segurança normalmente dispersas por linha de comandos.

O objetivo é simples: tornar o reconhecimento de segurança **acessível, organizado e profissional** — quer para quem está a aprender, quer para quem já trabalha na área.

> ⚠️ **Uso responsável**: o FURAR.PT destina-se a testes em infraestruturas próprias ou com autorização explícita do proprietário. O uso indevido contra sistemas de terceiros é ilegal.

### Para quem é o FURAR.PT?

| Perfil | Como usa a plataforma |
|---|---|
| 🎓 **Estudantes de Cibersegurança** | Praticam com ferramentas reais num ambiente controlado e aprendem através do sistema de quizzes |
| 🏢 **Equipas de Segurança / DevOps** | Fazem reconhecimento de perímetro, diagnóstico de rede e geram relatórios de auditoria |
| 🔬 **Pentesters e Bug Bounty Hunters** | Centralizam a fase de reconhecimento e aceleram a enumeração de alvos |

---

## 🚀 Funcionalidades

### 🔍 Reconhecimento de Infraestrutura
- **DNS & Domínios** — registos completos (A, MX, TXT, NS...), deteção de DNSSEC, transferências de zona inseguras e enumeração de subdomínios
- **WHOIS** — dados de registo, alertas de expiração de domínio e deteção de privacidade de registo
- **SSL/TLS** — validação de cadeias de certificados, protocolos suportados e testes a vulnerabilidades conhecidas (Heartbleed, POODLE, FREAK, entre outras)
- **HTTP & Tecnologias Web** — análise de cabeçalhos de segurança e deteção de servidor, CMS, frameworks e CDN em uso

### 🛡️ Scanners de Segurança
- **Port Scanning** — desde varreduras rápidas às portas mais comuns até auditorias completas com deteção de sistema operativo e serviços
- **Web Application Scanning** — deteção de configurações inseguras, software desatualizado, cabeçalhos em falta e outros indicadores de risco
- **FURAR Scan** — a ferramenta-assinatura da plataforma: orquestra múltiplos scanners em paralelo para uma análise 360° de um único alvo, num só relatório

### 📊 Gestão e Relatórios
- **Dashboard** com estatísticas em tempo real e histórico de scans
- **Relatórios PDF profissionais**, com verificação de integridade por hash SHA256
- **Sistema de Quizzes** educacionais sobre DNS, vulnerabilidades, criptografia e redes, com ranking e progressão
- **Painel Administrativo** para gestão de utilizadores e atividade

---

## 🏗️ Tecnologia

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

A plataforma é construída em **Python/Flask** com base de dados **SQLite**, frontend em **TailwindCSS** e JavaScript moderno, e integra ferramentas de segurança de referência da indústria (como `nmap`, `nikto`, `dig` e `openssl`) por trás de uma interface web unificada.

Arquitetura **self-hosted** — os dados e resultados de scans ficam sob controlo total de quem os gera, sem dependência de serviços cloud de terceiros.

---

## 🔒 Segurança

O FURAR.PT foi desenhado com a segurança dos próprios utilizadores como prioridade:

- ✅ Autenticação segura com passwords em hash
- ✅ Sessões protegidas (cookies HTTPOnly / Secure)
- ✅ Rate limiting em endpoints críticos
- ✅ Deteção e bloqueio automático de IPs suspeitos
- ✅ Registo de auditoria completo de ações
- ✅ Verificação de integridade dos relatórios (SHA256)

---

## 🌐 Aceder à Plataforma

O FURAR.PT está disponível publicamente em:

### 👉 **[furar.pt](https://furar.pt)**

Não é necessário instalar nada — basta criar conta e começar a explorar as ferramentas de reconhecimento e os quizzes de aprendizagem.

---

## 📊 Estado do Projeto

- ✅ Sistema de autenticação e gestão de utilizadores
- ✅ Suite de ferramentas de reconhecimento e scanning
- ✅ Geração de relatórios PDF profissionais
- ✅ Sistema de quizzes educacionais
- ✅ Painel administrativo
- 🔄 Em desenvolvimento: API pública, novas integrações e dashboards com gráficos avançados

---

## 👨‍💻 Autor

**Francisco Alagoa**
Curso de CTESP Cibersegurança · ISTEC
Trabalho Final de Curso

## 📄 Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

---

<div align="center">

**[⬆ Voltar ao topo](#-furarpt)**

Feito com ❤️ por Francisco Alagoa — [furar.pt](https://furar.pt)

</div>
