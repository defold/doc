---
title: Física no Defold
brief: O Defold inclui engines de física para 2D e 3D. Elas permitem simular interações de física newtoniana entre diferentes tipos de objetos de colisão.
---

# Física

As engines de física do Defold detectam sobreposições entre objetos de colisão e simulam como objetos dinâmicos reagem à gravidade, a forças e a colisões. Use física 2D para interações no plano XY e física 3D para interações que também dependem da profundidade.

O Defold oferece suporte às seguintes engines de física.

- **2D**
  - Box2D v2 (padrão)
  - Box2D v3
- **3D**
  - Bullet 3D (padrão)
  - [Box3D](#box3d)

Abra `game.project` no editor Defold e localize a seção <kbd>Física</kbd> (**Physics**). Defina <kbd>Tipo</kbd> (**Type**) como **2D** ou **3D**.

No manifesto do aplicativo, use [<kbd>Física 2D</kbd> (Physics 2D)](/manuals/app-manifest/#physics-2d) e [<kbd>Física 3D</kbd> (Physics 3D)](/manuals/app-manifest/#physics-3d) para escolher quais engines incluir. Selecione **None** para excluir um dos tipos de física.

O módulo `physics` oferece operações comuns, como escutar eventos de colisão e lançar raios. Para acessar diretamente os mundos e os corpos da simulação, use `b2d` com o Box2D, `bullet3d` com o Bullet 3D ou `b3d` com o Box3D.

Os principais conceitos das engines de física usadas no Defold são:

* **Objetos de colisão** - Um objeto de colisão é um componente usado para dar comportamento físico a um objeto de jogo. Um objeto de colisão tem propriedades físicas como peso, atrito e forma. [Aprenda como criar um objeto de colisão](/manuals/physics-objects).
* **Formas de colisão** - Um objeto de colisão pode usar várias formas primitivas ou uma única forma complexa para definir sua extensão espacial. [Aprenda como adicionar formas a um objeto de colisão](/manuals/physics-shapes).
* **Grupos de colisão** - Todos os objetos de colisão devem pertencer a um grupo predefinido, e cada objeto de colisão pode especificar uma lista de outros grupos com os quais pode colidir. [Aprenda como usar grupos de colisão](/manuals/physics-groups).
* **Mensagens de colisão** - Quando dois objetos de colisão colidem, a engine de física envia mensagens aos objetos de jogo aos quais os componentes pertencem. [Saiba mais sobre mensagens de colisão](/manuals/physics-messages)

Além dos próprios objetos de colisão, você também pode definir **restrições**, mais conhecidas como **juntas (joints)**. Elas conectam dois objetos de colisão e permitem limitar seu movimento ou aplicar forças que influenciam seu comportamento na simulação de física. [Saiba mais sobre juntas](/manuals/physics-joints).

Você também pode sondar e ler o mundo de física ao longo de um raio linear conhecido como **ray cast**. [Saiba mais sobre ray casts](/manuals/physics-ray-casts).


## Box3D

O [Box3D](https://github.com/erincatto/box3d) usa os mesmos componentes de objeto de colisão, grupos e máscaras, mensagens e eventos de colisão e a mesma API `physics.raycast()` que o Bullet.

### Ativar o Box3D {#enable-box3d}

1. Abra ou crie um [manifesto do aplicativo](/manuals/app-manifest) e defina <kbd>Física 3D</kbd> (**Physics 3D**) como **Box3D**.
2. Em `game.project`, atribua o manifesto em <kbd>Extensão Nativa ▸ Manifesto de App</kbd> (**Native Extension → App Manifest**) e defina <kbd>Física ▸ Tipo</kbd> (**Physics → Type**) como **3D**.
3. Compile ou empacote o projeto para executá-lo com a engine Box3D.

Para ajustar o solver ou ativar threads de trabalho em segundo plano, consulte as [configurações de projeto do Box3D](/manuals/project-settings/#box3d).

### Migrar do Bullet {#switching-from-bullet}

O Box3D oferece suporte a caixas, esferas, cápsulas, cascos convexos e malhas estáticas de triângulos. Para objetos móveis que usam uma malha de triângulos no Bullet, use um casco convexo ou uma combinação de formas primitivas. Mantenha os valores padrão de posição e rotação locais de uma malha estática e use a transformação do objeto de jogo para posicioná-la. [Saiba mais sobre as formas de colisão 3D](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Após a migração, teste novamente os comportamentos do jogo que dependem do momento dos contatos, de ricochetes ou de corpos em repouso. Talvez seja necessário reajustar as propriedades dos objetos de colisão ou as configurações do solver. O Box3D usa sua própria contagem de subpassos. A [API `bullet3d.constraint`](/manuals/physics-joints) é específica do Bullet.

## Unidades usadas pela simulação da engine de física

A engine de física simula física newtoniana e foi projetada para funcionar bem com unidades de metros, quilogramas e segundos (MKS). Além disso, a engine de física é ajustada para funcionar bem com objetos móveis de tamanho na faixa de 0,1 a 10 metros (objetos estáticos podem ser maiores) e, por padrão, a engine trata 1 unidade (pixel) como 1 metro. Essa conversão entre pixels e metros é conveniente em nível de simulação, mas do ponto de vista de criação de jogos não é muito útil. Com as configurações padrão, uma forma de colisão com tamanho de 200 pixels seria tratada como tendo 200 metros, o que está muito fora da faixa recomendada, pelo menos para um objeto móvel.

Em geral, é necessário escalar a simulação de física para que ela funcione bem com o tamanho típico dos objetos em um jogo. A escala da simulação de física pode ser alterada em *game.project* pela [configuração physics scale](/manuals/project-settings/#physics). Definir esse valor como, por exemplo, 0.02 significaria que 200 pixels seriam tratados como 4 metros. Observe que a gravidade (também alterada em *game.project*) precisa ser aumentada para acomodar a mudança de escala.


## Atualizações de física {#physics-updates}

É recomendado atualizar a engine de física em intervalos regulares para garantir uma simulação estável (em vez de atualizar em intervalos possivelmente irregulares dependentes da taxa de quadros). Você pode usar uma atualização fixa para física marcando a [configuração Use Fixed Timestep](/manuals/project-settings/#physics) da seção Physics no arquivo *game.project*. A frequência de atualização é controlada pela [configuração Fixed Update Frequency](/manuals/project-settings/#engine) da seção Engine no arquivo *game.project*. Ao usar um timestep fixo para física, também é recomendado usar a função de ciclo de vida `fixed_update(self, dt)` para interagir com os objetos de colisão do seu jogo, por exemplo ao aplicar forças a eles.


### Threads de trabalho do Box2D {#box2d-worker-threads}

Ao selecionar **Box2D Version 3** no Manifesto do aplicativo, você pode usar a opção **Box2D → Worker Count** no arquivo *game.project* para distribuir a simulação de física entre os núcleos da CPU.

```ini
[box2d]
worker_count = 3
```
O valor padrão é `0`. Nesse caso, o Defold executa a simulação na thread que fez a chamada. Com um valor entre 1 e 31, o Defold cria essa quantidade de threads de trabalho em segundo plano por mundo de física. A thread principal também participa da simulação. Assim, cada coleção de nível superior tem seu próprio mundo de física e seu próprio grupo de threads. A implementação legada do Box2D e o Bullet ignoram essa configuração.

O Defold conclui cada passo da simulação antes de retomar a lógica do jogo. Os scripts, as atualizações de transformações e a entrega de eventos continuam na thread principal.
As threads de trabalho preservam a frequência das atualizações de física e o comportamento das consultas síncronas. Quando um único quadro exige vários passos fixos de física, o Defold entrega os eventos de cada passo em lote assim que ele termina, antes de iniciar o próximo.
Se você registrar um listener com [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener), as threads de trabalho também podem coletar dados de contato em segundo plano antes de o Defold enviar o lote ao código Lua.

Em builds para Windows, Linux, macOS, Android e iOS com suporte a threads, o Defold usa os recursos nativos de escalonamento de cada plataforma. Em plataformas sem esse suporte, a engine registra um aviso e executa a simulação na thread que fez a chamada. Use o perfilador para comparar o desempenho do jogo com as threads de trabalho habilitadas e desabilitadas. Quando há poucos objetos de física, o tempo que o Defold gasta gerenciando e escalonando essas threads pode tornar a simulação mais lenta.


## Ressalvas e problemas comuns

Proxies de coleção
: Por meio de proxies de coleção, é possível carregar mais de uma coleção de nível superior, ou *mundo de jogo*, na engine. Ao fazer isso, é importante saber que cada coleção de nível superior é um mundo físico separado. Interações de física ([colisões, gatilhos](/manuals/physics-messages) e [ray-casts](/manuals/physics-ray-casts)) só acontecem entre objetos pertencentes ao mesmo mundo. Portanto, mesmo que os objetos de colisão de dois mundos estejam visualmente exatamente sobrepostos, não pode haver interação de física entre eles.

Colisões não detectadas
: Se você tiver problemas com colisões que não são tratadas ou detectadas corretamente, leia sobre [depuração de física no manual de Depuração](/manuals/debugging-game-logic/#debugging-problems-with-physics).
