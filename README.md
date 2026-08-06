# Instalação do Microsoft Office

Este guia descreve o processo de instalação do Microsoft Office utilizando a **Office Deployment Tool (ODT)** e um arquivo de configuração (`configuration.xml`).

## Pré-requisitos

* Windows 10 ou Windows 11
* Office Deployment Tool extraído na pasta:

```text
C:\Office
```

* Arquivo `configuration.xml` configurado conforme a versão do Office desejada.

## Passo a passo

1. Abra o **Prompt de Comando** como **Administrador**.

2. Acesse a pasta onde está a Office Deployment Tool:

```cmd
cd\
cd C:\Office
```

3. Execute a instalação utilizando o arquivo de configuração:

```cmd
setup.exe /configure configuration.xml
```

## Observações

* O arquivo `configuration.xml` define a edição do Office, idioma, aplicativos que serão instalados e outras opções.
* Durante a instalação, o Office será baixado diretamente dos servidores da Microsoft, caso os arquivos ainda não estejam presentes.
* Aguarde a conclusão do processo antes de fechar a janela do Prompt de Comando.

## Estrutura esperada da pasta

```text
C:\Office
│
├── setup.exe
├── configuration.xml
└── (demais arquivos da Office Deployment Tool)
```

## Referência

Para mais informações sobre a Office Deployment Tool, consulte a documentação oficial da Microsoft.
