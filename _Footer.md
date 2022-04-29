# Blueprint overview
O personagem foi criado a partir de uma Character Blueprint padrão denominada bp_mainChar. 

Nessa blueprint foram adicionados componentes extras:
Câmera: Na altura da cabeça do personagem, para ser a visão em primeira pessoa.
kickMesh: Mesh de perna com animação de chute, child da câmera da mesma forma que uma arma seria em um fps.
ObjectSlot: Esfera usada para pegar objetos do chão e trazê-los até sua posição.
GrabConstraint: Child de ObjectSlot necessária para segurar os objetos no ar. 

![](https://i.imgur.com/qORwpVR.png)

# Movimentação:
A movimentação é feita com dois eixos: Esquerda/Direita, Frente/Trás.
Cada um desses eixos foi associado a duas teclas como Axis Mappings. Axis Mapping permite atribuir um valor Scale a cada tecla. Os valores usados foram 1 e -1. Frente/Direita e Trás/Esquerda, respectivamente.

![](https://i.imgur.com/GGoj0tA.png)
Edit -> Project Settings -> Input -> Bindings, Axis Mappings

O mesmo foi feito com os eixos do mouse, Mouse X - horizontal e Mouse Y - vertical.

Esses valores são usados para movimentar o personagem através da seguinte blueprint criada no EventGraph da bp_mainChar:
![](https://i.imgur.com/AJPYXzs.png)
Essa blueprint coordena o movimento frente/trás, direita/esquerda.

InputAxis foi inserido através de rmb -> Inputs -> AxisEvents
GetActorVector foi inserido através de rmb -> Utilities -> Transformation
AddMovementInput foi inserido através de rmb -> Input -> AddMovementInput

O output de GetActorVector é passado ao campo World Direction do AddMovementInput. Esse valor é o vetor que dita o eixo do movimento.
O output de InputAxis é convertido a uma variável do tipo float, essa etapa não é necessária, mas pode ser útil para alterar esses valores independentemente dos Inputs. Essa variável é passada ao campo Scale Value de AddMovementInput. Esse valor dita a direção em que o personagem vai se mover, dentro do eixo definido em World Direction. 
Quando o valor é 0 (sem input) o personagem está parado. Valor 1: Input W ou D, personagem se move frente ou direita. Valor -1: Input S ou A, personagem se trás ou esquerda.

O personagem se move na velocidade definida em Max Walk Speed encontrada nos Details do component Character Movement.

A blueprint que controla movimentação da câmera funciona da mesma maneira.
![](https://i.imgur.com/Doy7J7B.png)

AddController Yaw Input foi definido em rmb -> Pawn -> Input -> AddControllerYawInput
Ele controla a câmera no eixo X.
AddController Pitch Input foi definido em rmb -> Pawn -> Input -> AddControllerPitchInput
Ele controla a câmera no eixo Y.

# Sistema de bhop simplificado

![](https://i.imgur.com/gA0SOhM.png)

InputAction Jump lê quando o jogador realiza o input associado ao pulo, definido como barra de espaço.
![](https://i.imgur.com/IuwRy7d.png)

