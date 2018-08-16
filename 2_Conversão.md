# Conversão
> Instruções para alimentar os dados da API e visualizar os dados na aplicação na intranet

## Requisitos
* Ter realizado o [setup deste projeto](https://github.com/SPURB/piu-monitoramento-backend/wiki/Setup)
* Acesso de leitura do diretório `\\spurbsp01\PIUs_Monitoramento`
* Acesso de gravação do diretório `\\spurbsp163` 

## Instruções
1. Copie do diretório da rede os arquivos 
* `\\spurbsp01\PIUs_Monitoramento\02_Sistema monitoramento\PIU_Documentacao.xlsx` e
* `\\spurbsp01\PIUs_Monitoramento\02_Sistema monitoramento\Alimentação Json\dadosexcel.xlsx` ([instruções para criar este arquivo](https://github.com/SPURB/piu-monitoramento-backend/wiki/2_Como-criar-arquivo-dadosexcel.xlsx))

2. Inclua no diretório `input` deste projeto os dois arquivos copiados

![inclua os arquivos no diretório input](https://lh3.googleusercontent.com/u/0/d/1G-45KSDGIYfdPs66bZyhiN4NUCnqX7Pf=s1600-k-iv1)

4. Abra o diretório pelo prompt com o comando 
```
cd local/deste/projeto/no/computador
``` 

![Ir para local pelo prompt](https://lh3.googleusercontent.com/u/0/d/1D9Zte9d20LWrKjbVdhi_OC3LHVrrjWT5=s1600-k-iv1)

5. No prompt digite o comando 
```
node createJson.js
```
Se der tudo certo deve receber duas mensagens de sucesso. Serão criados dois arquivos no diretório `output`

![execute o comando node createJson.js](https://lh3.googleusercontent.com/u/0/d/1f9AzuhUDP_t-FhvjhR0-NeBNhDx01roZ=s1600-k-iv1)

6. Copie os arquivos do diretório `output` (`hiperlinks.json`e `monitoramento.json`)

7. Vá para o diretório da rede `\\spurbsp163\xampp\htdocs\piu-monitoramento-backend\output` e cole os arquivos copiados

8. Visualize as alterações acessando a url da aplicação na intranet [http://spurbsp163:7080/gestaourbana/piu-monitoramento/](http://spurbsp163:7080/gestaourbana/piu-monitoramento/)

> Para ter certeza da atualização recarregue a página esvaziando o cache (`ctrl`+`shift`+`R`)