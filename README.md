# 🐑 Pastora

Plataforma de gestão de fazenda. O primeiro módulo é de ovinocultura, com identificação dos animais por leitor RFID de brinco.

> 🔒 Código-fonte privado. Este repositório é uma apresentação do projeto.

<!-- Adicione aqui um print ou GIF com dados fictícios: ![Pastora](screenshots/ficha.png) -->

## O problema
No curral, o produtor precisa achar o animal e registrar o manejo rápido, muitas vezes em um celular simples e com internet ruim.

## Principais funcionalidades
- Leitura do brinco RFID abre a ficha do animal
- Pesagem em sequência, saúde e medicamentos com controle de carência
- Lotes, maternidade, eventos reprodutivos e genética (com alerta de consanguinidade)
- Dashboard de indicadores, agenda e relatórios
- Importação de animais por planilha
- Várias fazendas por usuário, com papéis de acesso

## Stack
- **Backend:** NestJS 11, TypeORM, PostgreSQL 17
- **Frontend:** Angular 20 (standalone + signals)
- **Infra:** Docker, Nginx, Oracle Cloud, deploy automático

## Arquitetura
```
Celular / PC + leitor RFID -> Nginx -> API NestJS (serve o Angular) -> PostgreSQL
```

## Decisões técnicas
- **Mobile-first e leve:** telas carregadas sob demanda e gráficos sem biblioteca externa.
- **Leitor RFID:** distingue a leitura do aparelho da digitação humana pelo ritmo das teclas.
- **Isolamento por fazenda:** toda rota confere o vínculo do usuário.

## Status
Em produção, com novos módulos em desenvolvimento.
