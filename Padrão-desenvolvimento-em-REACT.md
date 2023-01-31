
### Segue a estrutura de pastas do InOut-Web **Obs:** A estrutura ainda está sendo feita, então pode sofrer alteração (inclusive essa wiki)<br>
![image](https://user-images.githubusercontent.com/106357289/191873855-858d9ea6-e84b-46a3-9915-197d911baedf.png)

### Todo o conteúdo programável deverá estar dentro da pasta src.

**`assets:`** Todo conteúdo em formatos relacionados a imagem, mp3 e etc;<br><br>
**`commom:`** Arquivos que são comuns para todo o projeto, ou seja, algo usado em todo o projeto;<br><br>
**`components:`** Componentes que vão ser usados durante o projeto, por padrão toda pasta de componente tem um arquivo jsx que é a implementação do componente e um arquivo style.js, que é a estilização de cada componente, cada arquivo de implementação pode ter vários tipos do componente do contexto. _**Ex:**_ O arquivo jsx do componente botão pode ter vários tipos de botões dentro. _Ainda é possível organizar mais colocando em diferentes pastas e arquivos no futuro._ <br><br> ![image](https://user-images.githubusercontent.com/106357289/191874235-7d7127e9-1b54-4fa5-b22d-b19df7c911d7.png)
<br><br>
**`config:`** Todos arquivos relacionados a configuração dessa parte do projeto ficarão nesta camada;<br><br>
**`pages:`** Todas as páginas ficarão nesta camada. _**Ex:**_ Login, Registro etc. Cada página nova deverá ir dentro de uma nova pasta dentro da camada pages, e dentro desta pasta ficara um arquivo jsx que será a implementação da página, e um arquivo styles.js que será a estilização para aquela página em específico;<br><br>
**`services:`** Nesta camada ficarão armazenados todos as chamadas de api do backend, cada uma em uma pasta. _**Ex:**_ Tenho uma api no serviço de login, então devo fazer essa chamada no arquivo js dentro da pasta na qual ficará armazenada todas as chamadas desse serviço.<br><br>
**`styles:`** Todos os styles que são usados em comum no projeto ficarão armazenados nesta camada, ou seja, toda page e todo componente poderá ter seu style próprio para estilizar algo em específico, porém terão arquivos de estilização global que todo o projeto vai poder usar