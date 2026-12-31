# Biblioteca pública de automações

Este repositório hospeda a distribuição pública dos workflows reutilizáveis do BaseRepo. Ele atende exclusivamente a projetos públicos da conta.

## Workflows publicados

- .github/workflows/reusable-readme.yml: geração de README por Pull Request.
- .github/workflows/reusable-ci.yml: verificações para Python, Rust, Web e Unity.
- .github/workflows/reusable-security.yml: CodeQL e revisão de dependências.
- actions/readme-generator: componente utilizado pelo workflow público de README.
- templates/automations/readme/generate_readme.py: implementação do gerador.

## Integração com o BaseRepo privado

A origem de manutenção e o instalador central permanecem no repositório privado LeonardoCorreia08/BaseRepo. Os arquivos desta biblioteca são a distribuição pública dos componentes necessários para projetos públicos.

O instalador escolhe automaticamente esta biblioteca para repositórios públicos e o BaseRepo privado para repositórios privados. Os projetos recebem apenas pequenos arquivos de chamada em .github/workflows; a lógica principal continua nesta biblioteca.

## Atualização e segurança

- Ao alterar um workflow privado correspondente, revise e sincronize sua cópia pública.
- Não copie secrets, chaves, dados pessoais, projetos privados, logs ou documentação interna para este repositório.
- A chave OpenAI é recebida como secret do repositório chamador.
- O gerador envia apenas README, documentação textual e manifestos selecionados; não envia o conteúdo dos arquivos de código-fonte.
- A filtragem de possíveis segredos é heurística e não garante a identificação de todos os dados sensíveis.
- Revise ações de terceiros, versões utilizadas e permissões antes de alterações relevantes.

## Configuração nos projetos públicos

Depois que os arquivos de chamada forem instalados e integrados por Pull Request:

- README com IA: configure OPENAI_API_KEY no repositório que executará a geração.
- CI e Build: selecione a tecnologia na execução manual e mantenha os arquivos de dependências e comandos esperados pelo projeto.
- Auditoria: configure CODEQL_LANGUAGES quando necessário. CodeQL e Dependency Review dependem dos recursos habilitados no GitHub.

A instalação não modifica automaticamente o README principal nem arquivos da aplicação.
