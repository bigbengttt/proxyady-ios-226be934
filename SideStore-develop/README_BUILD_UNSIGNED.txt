Workflow corrigido:
- Apaguei workflows antigos com actions v6/v7 e macos/xcode inválidos.
- Deixei só .github/workflows/build-unsigned-ipa.yml.
- O workflow baixa dependências vazias do SideStore antes do build.
- Usa actions/checkout@v4, upload-artifact@v4 e macos-15.
- Gera artefato: SideStore-unsigned.ipa
