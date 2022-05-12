Projeto Unreal 4 de Johann Alfeu, Emiliano e Gabriel Matusiak

**ÁUDIO DINÂMICO:**

**1 - Som de passos variados para superfícies diferentes**

Primeiramente, precisamos buscar os efeitos sonoros que pretendemos usar no nosso projeto, você pode pesquisar em sites de efeitos sonoros ou gravar eles você mesmo, lembre-se também de procurar as variações para esses passos, no exemplo em que vamos trabalhar, vamos usar 3 tipos diferentes de passo para 3 materiais diferentes.

Logo após conseguir esses efeitos sonoros, vamos adicioná-los ao nosso projeto, para fazer isso, basta arrastar os arquivos para alguma pasta dentro do seu projeto.

![image](https://user-images.githubusercontent.com/79868688/168147877-bf7595dd-9530-4093-bb53-8b6fc770ce4b.png)

Para cada variação dos passos, vamos criar suas respectivas pastas separadas para ficar mais organizado.

![image](https://user-images.githubusercontent.com/79868688/168147934-b3a22813-d978-40db-be75-9f1b15980711.png)

Primeiramente, vamos abrir a pasta “DIRT” e mexer com os arquivos lá dentro. A primeira coisa que vamos adicionar, é uma “Sound-Cue”, clicando com o botão direito em qualquer parte da pasta e dentro da opção “Sounds”, clique no objeto “Sound-Cue”.

![image](https://user-images.githubusercontent.com/79868688/168148002-efb40ba6-06d9-4813-a918-87bf32e44b0e.png)

Vamos renomear a Sound-Cue para “DirtFootstep” e clicar duas vezes em cima dela, abrindo seu painel de edição. Dentro do painel de edição, vamos arrastar os arquivos que estão na pasta DIRT para dentro da Sound-Cue.

![image](https://user-images.githubusercontent.com/79868688/168148034-18fc607b-91d7-4b34-a57e-9063f9b27839.png)

Depois de adicionar os arquivos na Sound-Cue, vamos adicionar uma função de Random e um Modulator. A função random vai randomizar a ordem em que os sons vão tocar, evitando repetir o mesmo som várias vezes enquanto caminha, por isso é importante ter pelo menos mais de 2 efeitos sonoros. O modulator vai servir para definir valores aleatórios de tom e volume para variar um pouco os sons, a adição desse efeito não é obrigatória.

![image](https://user-images.githubusercontent.com/79868688/168148076-198fe225-0c59-4df4-b200-74e9fa0008ea.png)

Depois de ter feito isso, podemos salvar, e fechar a Sound Cue.

Agora vamos acessar as preferencias do projeto, indo em Edit -> Project Settings...

![image](https://user-images.githubusercontent.com/79868688/168148184-13d69ac6-5028-4691-aadd-f72347a3bd91.png)

Dentro das configurações, na aba “Engine” ao lado, procure a opção “Physics”. Na aba Physics, vamos descer até encontrar a aba “Physical Surface”, e dentro dela, vamos adicionar os tipos de superfície que vamos usar no projeto.

![image](https://user-images.githubusercontent.com/79868688/168148223-e166d5c7-a432-4def-a6de-6302621d27fa.png)

No momento, vamos adicionar apenas “Grass” e “Dirt” e deixamos Default para qualquer outra superfície além dessas duas.

Depois de ter criado essas superfícies físicas, voltamos à pasta “DIRT” que estávamos trabalhando, e clicamos com o botão direito do mouse em qualquer parte dela para criar um material físico, e vamos renomear este material para “Dirt_Footstep_PM”.

![image](https://user-images.githubusercontent.com/79868688/168148412-8f1e34e5-f82b-4854-8ade-639ff56ecd35.png)

Dentro desse material físico, vamos aplicar a propriedade que criamos no passo anterior, na última opção chamada “Physical Properties”, vá até “surface type” e selecione a superficie “Dirt” que criamos.

Lembrando que este processo inteiro até agora deve ser repetido entre todas as variações de passos que você tiver.

Suas pastas devem estar assim agora:

![image](https://user-images.githubusercontent.com/79868688/168148486-8777b972-2636-4260-a85c-1508e7d2b8d4.png)
![image](https://user-images.githubusercontent.com/79868688/168148509-3b0e6ae9-d2f6-423f-ae9e-d816174fd6ce.png)
![image](https://user-images.githubusercontent.com/79868688/168148535-7d0fc5c8-9178-4f9d-91e2-4794a6f1e01f.png)

(a pasta “NORMAL” não tem um material físico pois vamos usa-la como superfície default)

Com tudo isso feito, vamos para as animações que vão tocar esses áudios.

Como um exemplo, vamos entrar na pasta “Mannequin -> Animations” e vamos selecionar a animação de correr “ThirdPerson_Run”. Clicando duas vezes na animação, um menu de edição irá abrir.

![image](https://user-images.githubusercontent.com/79868688/168148592-3324a248-fbd7-4fb7-ae6f-e1aac528fcc3.png)

Vamos pausar a animação no frame em que o personagem encosta com o pé no chão pela primeira vez e dentro timeline, na aba “Notifies” vamos clicar com o botão direito, e selecionar “Add Notify” e vamos criar um novo Notifier.

![image](https://user-images.githubusercontent.com/79868688/168148678-6893be62-ef39-4e0f-9410-86788871832a.png)

Vamos chamar esse notifier de “FootstepNotify”, e ele vai servir para chamar uma função na máquina toda vez em que o personagem tocar no chão.

![image](https://user-images.githubusercontent.com/79868688/168148769-ba831e92-9576-4ae4-b215-0296ef2663d1.png)

Com isso feito, podemos salvar e fechar essa janela de edição. Vamos agora abrir a blueprint de animação do personagem, localizada na mesma pasta dessas animações.

![image](https://user-images.githubusercontent.com/79868688/168148809-65c98b89-78cd-40ad-b909-1f572bba7540.png)

Dentro da blueprint de animação, vamos ao “Event Graph” e mexer um pouco com os nodes.

A primeira função que vamos chamar é o notifier que criamos dentro da animação de correr, para fazer isso, clicamos com o botão direito do mouse no espaço de blueprints, e adicionamos o “FootstepNotify”.

![image](https://user-images.githubusercontent.com/79868688/168148862-eac7722d-4866-49b0-adbd-2e3f1376dc6d.png)

Puxando deste evento, vamos adicionar a função “LineTraceByChannel”, que serve para analisar o caminho em que o player percorre. Para saber a localização e posição certa do player, vamos clicar em uma parte vazia do blueprint e chamar o “Get Player Character” e um “GetActorLocation”, isso vai manter a posição do player sempre checada para que não haja problemas. A função “GetActorLocation” não tem como posição inicial os pés do player, então para arrumar isso, teremos que puxar o node de Return Value dela e adicionar um “Vector - Vector”.

![image](https://user-images.githubusercontent.com/79868688/168148940-ddda2e55-ba7f-4f8c-9c27-969cdfcd09e0.png)

No valor Z dessa função, colocaremos um valor de 150, para que a checagem de superfície fique diretamente abaixo dos pés do player, esse valor pode variar se você tiver um modelo com bones diferentes.

Adicionando todos juntos, seus blueprints devem estar desse jeito:

![image](https://user-images.githubusercontent.com/79868688/168149307-2a536e9b-02cc-4770-9d25-a9a9489732ac.png)

Puxando o node Out Hit de “LineTraceByChannel”, vamos adicionar a função “Break Hit Result” que vai trazer os resultados da checagem de passos, clique na setinha dentro dessa função para mostrar mais detalhes sobre. Também do Out Hit, vamos chamar a função “Get Surface Type” que vai servir para puxar os tipos de superfície que criamos, puxando um node dessa função, chamaremos “Switch on EPhysicalSurface” nela vai ter os nodes com as devidas superfícies. Conecte “LineTraceByChannel” com um branch à essa função e conecte o Return value de “LineTraceByChannel” como condição nesse branch.

Seus blueprints devem estar desse jeito:

![image](https://user-images.githubusercontent.com/79868688/168149377-1d4275fe-9142-4be9-893a-dda951fe085e.png)

Para finalizar, vamos adicionar os efeitos sonoros, puxando cada um de seu devido node no “Switch on EPhysicalSurface”. Ao puxar o node, pesquise “Play Sound at Location” e dentro da função, selecione sound, e procure a devida Sound Cue criada para esta superfície. Arraste o node de location de “Break by Result” para o location dessas funções de som.

![image](https://user-images.githubusercontent.com/79868688/168149432-4d9cd95f-1072-442b-9d82-4ab9160d3aa7.png)

Neste exemplo usamos apenas 3 tipos diferentes de passos, mas isso pode ser aplicado com muito mais variações.

**2 - Transição de som ambiente de acordo com o cenário**

Neste exemplo, vamos utilizar dois efeitos sonoros diferentes, um para quando o player estiver do lado de fora e outro quando o player estiver dentro da caverna.

![image](https://user-images.githubusercontent.com/79868688/168149545-b0f978b4-ad88-4b5b-9480-1683bdb70f5f.png)

Lembre-se sempre de adicionar seus arquivos no formato WAV para melhor qualidade.

Depois de adicionar os arquivos, vamos clicar duas vezes em cima de cada um, e checar a opção "Looping" na aba de detalhes.

![image](https://user-images.githubusercontent.com/79868688/168149594-43ff7ce9-31fa-422f-ad2c-e84358d0f875.png)

Isso fará com que o efeito sonoro repita depois de terminar sua duração.

Agora vamos adicionar nossos efeitos sonoros ao mundo.

![image](https://user-images.githubusercontent.com/79868688/168150053-5a99eb77-c5b4-4e7f-bf9b-325ee2961df7.png)

Para demonstrar melhor, colocamos o áudio da caverna dentro da estrutura da mesma. Após adicionar os efeitos sonoros ao mundo, você percebe que os dois começam a tocar ao mesmo tempo, para arrumar isso, clicamos no objeto de som que queremos que toque apenas dentro da caverna, e na aba de detalhes, procuramos e desabilitamos a opção "Auto Activate". Isso vai impedir que o objeto seja inicializado com o jogo.

![image](https://user-images.githubusercontent.com/79868688/168150356-7b2c8c40-4e3c-4b2a-8f4f-c4b8233c74d5.png)

Com tudo isso feito, vamos agora adicionar um "Box Trigger" dentro dessa estrutura de caverna. para encontrar esse objeto, basta entrar na pasta "Basic" ou pesquisar na barra de procura acima.

Arraste o Box Trigger ao mundo, e encaixe-o na sua geometria.

![image](https://user-images.githubusercontent.com/79868688/168150390-5b9528de-4d43-4364-9937-78e549ef58c1.png)

Agora você deve ter esse trigger verde em volta da sua geometria.

Selecionando o objeto Box Trigger que acabamos de colocar no mundo, vamos seguir para a aba de Blueprints acima e selecionar "Open Level Blueprint".

![image](https://user-images.githubusercontent.com/79868688/168150444-91793d7c-d3b7-40c0-b9ff-9e870aabf4e4.png)

Com o Box Trigger selecionado, vamos adicionar um evento de começo para quando o player entrar no range de colisão da caixa clicando com o botão direito do mouse em alguma parte da blueprint, e seguindo esse caminho:

![image](https://user-images.githubusercontent.com/79868688/168150489-e6549a43-4f28-46d7-a472-5fd78462a51b.png)

Agora voltamos ao layout da unreal, e selecionamos o áudio de "WIND", ao voltar à esta aba de blueprint, poderemos clicar com o botão direito, e adicionar esse áudio como referência.

![image](https://user-images.githubusercontent.com/79868688/168150532-79a62fd1-9eb6-4bab-ade5-a786976cc23d.png)

Após isso, puxe o node da referência que criamos, e adicione um "Fade Out", e ligue essa função com o evento do Box Trigger. Você pode testar quais valores ficam bons para a sua experiência, mas para o exemplo, vamos deixar o valor de "Fade Out Duration" como 2 segundos.

![image](https://user-images.githubusercontent.com/79868688/168150576-ef09c7c2-02c5-4b09-b707-587f078f10e3.png)

Agora vamos selecionar o objeto de som "CAVE" dentro da caverna, voltar ao blueprint e seguir os mesmos passos, mas ao invés de adicionar um "Fade Out", será adicionado um "Fade In".

![image](https://user-images.githubusercontent.com/79868688/168150619-a41c2cdd-45fc-48a9-a251-35760dc9746c.png)

Esse esquema de blueprint vai fazer com que ao entrar nessa caixa de colisão, o som atual terá seu volume zerado, e outro som irá tomar conta do cenário, no caso, o som de vento será trocado por um som ambiente de caverna.

Para fazer com que o som de vento volte após o player sair da caverna, basta selecionar novamente o Box Trigger no mundo, e chamar um "End Overlap" ao invés do Begin Overlap que usamos antes.

![image](https://user-images.githubusercontent.com/79868688/168150754-b32059fb-2f43-42f3-b9b2-e8b966bf8f1e.png)

Agora podemos copiar e colar as funções do esquema de cima, porém vamos trocar de lugar os sons, para que assim, o som de caverna seja trocado pelo som de vento.

![image](https://user-images.githubusercontent.com/79868688/168150802-3fa9e955-40ee-4d4b-96a5-a2eb2e714833.png)

**BÔNUS - Adicionar efeito de eco dentro da caverna**

A maneira de adicionar algum efeito sonoro à sua caixa de colisão, é bem simples. Primeiro, vamos na nossa pasta de efeitos sonoros, e vamos criar um "Reverb Effet"

![image](https://user-images.githubusercontent.com/79868688/168150863-1b8328ce-fe10-4bd4-9543-70485b8c3fdc.png)

Após isso, vamos adicionar um "Audio Volume" no mundo. Pode ser um pouco complicado de ver, mas vamos coloca-lo no mesmo lugar da Box Trigger.

![image](https://user-images.githubusercontent.com/79868688/168150888-a3943e6d-2dcd-401e-a101-96dcd73e7180.png)

Dentro dos detalhes do Audio Volume, na aba "Reverb" vamos adicionar o Reverb que criamos na nossa pasta de efeitos sonoros.

![image](https://user-images.githubusercontent.com/79868688/168150955-da42770f-bbaf-46d9-8657-6ebc329b8c69.png)

Agora você pode brincar com os valores do Reverb e deixa-los como você preferir.

Link para música do boss: https://youtu.be/trl_KFT3uLs































