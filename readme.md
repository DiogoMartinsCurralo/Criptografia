# Multi-Cipher Benchmark

Aplicação web para comparar o desempenho de algoritmos de criptografia: RC4 (implementação manual), AES, Rabbit e TripleDES (via CryptoJS).

## Funcionalidades
- Benchmark de execução e memória por arquivo carregado (RC4, AES, Rabbit, 3DES).
- Configuração do número de iterações (loops) para testes (`updateIterations`).
- Implementação RC4 manual: [`rc4EncryptDecrypt`]
- Uso de CryptoJS para AES, Rabbit e TripleDES: [`libEncrypt`]
- Geração da chave aleatória para teste: [`generateKey`]
- Download da chave (.key) e do ficheiro RC4 gerado: [`downloadBlob`](App.html), [`finishEncryptUI`]
- Visualização das métricas (tempo, throughput, memória) e barras relativas: [`updateMetricsUI`]
- Fluxo de decrypt RC4 utilizando ficheiro .rc4 + .key: [`processDecryptStart`]
- Reset da interface para novos testes: [`resetUI`]

## Como usar
1. Abra [App.html] e execute Live Server(por exemplo).
2. Ajuste o número de iterações.
3. Faça o upload do ficheiro a testar; aguarde os benchmarks.
4. Transfira a chave (.key) e o ficheiro RC4 gerado.
5. Para decifrar, carregue o .rc4 e a .key e clique em "Decrypt File".

## Dependências
- TailwindCSS (UI)
- Font Awesome (ícones)
- CryptoJS (cifras): utilizado em [`libEncrypt`]

## Observações
- RC4 é implementado em JS (stream cipher manual) e serve apenas para teste/benchmark, não para uso seguro em produção.
- Métricas por iteração são médias (tempo por iteração e delta de memória).

Arquivo principal: [App.html]