Painel pessoal para consulta no celular.

`feed.enc.json` e os demais arquivos `.enc.json` são pacotes cifrados (`AES-256-GCM`, chave derivada de senha com `PBKDF2-SHA256`).
A página só decifra os dados localmente depois que a senha é digitada no aparelho. Não há nenhum dado pessoal ou da carteira legível neste repositório.
