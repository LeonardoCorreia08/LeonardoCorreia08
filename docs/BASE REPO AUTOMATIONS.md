# Biblioteca pública de automações

Este repositório de perfil hospeda cópias públicas e reutilizáveis dos workflows centrais do BaseRepo, para que repositórios públicos da conta possam chamá-los.

## Workflows publicados

- `.github/workflows/reusable-readme.yml`: geração de README com IA via Pull Request.
- `.github/workflows/reusable-ci.yml`: testes e build para Python, Rust, Web e Unity.
- `.github/workflows/reusable-security.yml`: CodeQL e revisão de dependências.

## Origem privada e atualização

A origem principal e privada das automações continua em `LeonardoCorreia08/BaseRepo`. Os arquivos deste repositório são uma distribuição pública das partes necessárias para atender projetos públicos.

Ao atualizar os workflows privados do BaseRepo, revise e sincronize manualmente os arquivos públicos correspondentes. Não sincronize secrets, chaves, dados pessoais, projetos privados, logs ou documentação interna para este repositório.

## Segurança

- Os workflows públicos não contêm tokens nem credenciais.
- A chave OpenAI é recebida como secret do repositório chamador.
- O gerador de README envia somente README, documentação textual e manifestos selecionados; o conteúdo do código-fonte não é enviado.
- Os workflows precisam de revisão antes de mudanças relevantes; revise actions de terceiros e fixe versões conforme a política de segurança adotada.
- A análise CodeQL e Dependabot estão sujeitas à disponibilidade e aos recursos habilitados no GitHub.
