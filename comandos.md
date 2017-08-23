#### Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  

cat <arquivo> -n  

#### Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  

find ./ls2017 -name "*.txt" -exec wc -l {} + | sort -rn  

#### Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.  

ls -lR ./ls2017/*Test.java | wc -l  

#### Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.  

grep -R "main" ./ls2017  

### Atividade Supervisionada 

#### qual a função do comando history?  

O comando history exibe os últimos comandos executados pelo bash.  

#### qual o utilitário empregado para exibir a documentação de determinado comando?  

O utilitário man. Uso: man <comando>  

#### qual a função do utilitário ou comando rsync?  

O comando/utilitário rsync serve sincronizar de forma remota os dados entre duas máquinas diferentes usando protocolo SSH.  

#### qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?  

tail -f <nome do arquivo>