# Leitor QR — 40 anos Ciência da Computação / PUC Minas

1. Crie uma planilha em https://sheets.google.com. Copie o ID entre `/d/` e `/edit` na URL.
2. Na planilha, abra Extensões > Apps Script. Cole o conteúdo de Code.gs. Preencha PLANILHA_ID e CHAVE (use uma chave longa, aleatória e exclusiva do evento). Execute configurar e autorize. Ajuste o fuso da planilha para São Paulo.
3. Em Implantar > Nova implantação > Aplicativo da Web, selecione executar como você e acesso Qualquer pessoa, se permitido pela organização. Copie a URL terminada em /exec. Se a conta institucional impedir acesso anônimo, esta versão exige outra configuração de backend.
4. No index.html, substitua COLE_A_URL_DO_APPS_SCRIPT_AQUI pela URL copiada. Não coloque a chave no HTML.
5. Em um repositório GitHub, envie index.html e logo-40-anos.png à raiz. Em Settings > Pages, publique a branch main, pasta / (root). Abra a URL HTTPS fornecida no celular, informe a chave e autorize a câmera. Não é necessário publicar Code.gs no GitHub.
6. Faça leituras de teste em Android/iPhone e confira a planilha. A página exige internet. O contador é local à sessão, não o total da planilha. Uma nova leitura do mesmo código após cinco segundos é permitida; a chave de idempotência impede duplicação de uma mesma tentativa reenviada.

## Limitações
Esta versão usa JSONP para receber confirmação do Apps Script entre origens. A chave e o QR são parâmetros HTTPS e podem aparecer em logs; use somente identificadores opacos, não CPF, dados pessoais ou segredos. Para uso institucional com dados sensíveis, prefira backend autenticado com POST e controle de acesso individual. Não compartilhe a chave fora da equipe. A implantação e o teste real da câmera e da planilha devem ser realizados pelo responsável. A marca foi recortada de uma arte comemorativa anterior, não de um arquivo vetorial oficial isolado.
