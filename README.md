# 🗂️ Organizador de Arquivos

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

## 📋 Sobre o projeto

O **Organizador de Arquivos** é um script para manter uma pasta de uso frequente, como Downloads, organizada sem classificar cada arquivo manualmente.

### Como funciona na prática

1. Configure o caminho da pasta de origem em `app.py`.
2. Ao iniciar, o script agenda verificações a cada dez segundos enquanto estiver aberto. Em cada rodada, cria as subpastas necessárias e move os arquivos pela extensão, como imagens, documentos, planilhas e compactados.

### Como o projeto é construído

Python usa `schedule` para as verificações e `shutil` para mover os arquivos. A rotina analisa os arquivos diretamente na pasta de origem e mantém as subpastas existentes.

## 🗂️ Estrutura do projeto

```text
projeto-arquivos-organizados/
├── app.py            # Classifica e move os arquivos da pasta por extensão
├── requirements.txt  # Dependências do script
└── README.md         # Documentação do projeto
```

## ✨ Funcionalidades

- Organização de arquivos em diretórios.
- Possibilidade de adicionar novas funcionalidades conforme necessidade.

## 🚀 Como executar

1. Certifique-se de ter o Python instalado.
2. (Opcional) Crie e ative um ambiente virtual:
   ```pwsh
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. Execute o arquivo principal:
   ```pwsh
   python app.py
   ```

## 📦 Requisitos

- Python 3.7 ou superior

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)

## 📄 Licença

Este projeto está sob a licença MIT.
