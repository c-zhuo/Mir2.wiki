接下来开始UI层（由于精灵层比较复杂，放到最后）。

### 底部UI的实现

热血传奇的底部UI是比较大的图片：

![bottom](https://github.com/chenzhuo1992/Mir2/blob/master/doc-image/6-bottom.jpg?raw=true)

以下称这张图为“底UI”。底UI的尺寸是800x251，相当于半个游戏屏幕面积。所以一开始设计的时候提到，将UI独立出来放在单独的canvas，然后进行低频绘制。那么按钮、聊天框、血球要不要单独切出来呢？

比如右侧的4个蓝色小按钮，是否应该从底UI抽离出来，单独写渲染逻辑呢？

#### 底UI中的按钮

我们**判断一个局部是否需要从整体抽离出来的关键是，看它存不存在“整体和局部不同时渲染”的情况**。例如某一个时刻底UI存在，而按钮不见了，那么按钮一定需要切出来。也许会问：这个局部是需要变化的，例如鼠标按下按钮时，按钮发光，那么是不是应该切出来？答案是不应该。我们完全可以把一个“发光按钮”放在按钮所在的位置，然后让它的透明度为0，并且当鼠标按下时，透明度改为1：

```
UI.add({
    name: 'buttomUI_button1',
    content: {
        img: './button1_hover.png'
    },
    style: {
        opacity: 0 // 宽高、位置不是重点，此处省略
    },
    events: {
        mousedown () {
            this.style.opacity = 1;
        },
        mouseup () {
            this.style.opacity = 0;
        },
        click () {
            // ...
        }
    }
});
```

而且，由于大部分情况下按钮是正常状态，所以这样做也是对性能最友好的方式。同时，这种设计也可以让底UI只负责渲染，而底UI的一个个子元素去对应各自的点击事件，也便于代码的维护。

#### 球形血条

热血传奇中的球形血条看起来是个立体的东西，其实只是图片的切换。假设空状态的球对应的图片为empty.png、满状态对应full.png。

例如玩家拥有100的最大法力值，当前还剩30，那么可以理解为底部30%绘制full.png这张图片、而顶部70%绘制empty.png.不过，出于逻辑简化和性能的考虑，可以将empty.png放到底UI上（参考上一张底UI的图），然后根据当前血量去用full.png来盖在上面。这样相当于不存在“空状态”对应的图层，只是把它作为背景，在上面根据当前状态来覆盖各种长度的“满状态”图。

下图展示了是怎样通过将满状态的贴图覆盖上去，来实现“血条”的：

![ball](https://github.com/chenzhuo1992/Mir2/blob/master/doc-image/7-ball.jpg?raw=true)

可以看到，**如果血量是充满的，我们可以将充满状态的图完全覆盖上去；当血量不满时，我们可以从满状态的图片中裁取一部分盖在空球上**。我们将他们的裁剪范围（Easycanvas里的sx、sy、sw、sh参数，其中s代表source，指源图片）与数据层绑定在一起，传递给Easycanvas（满状态的半球的尺寸为46x90）。涉及的变量计算较多，下面一一阐述。

```
var $redBall = UI.add({
    content: {
        img: 'full_red.png'
    },
    style: {
        sx: 0,
        sw: 46,
        sy: function () {
            return (1 - hpRatio) * 90;
        },
        sh: function () {
            return hpRatio * 90;
        },
        tx: CONSTANTS.ballStartX,
        ty: function () {
            return CONSTANTS.ballStartY + (1 - hpRatio) * 90;
        },
        tw: 46,
        th: function () {
            return 90 * hpRatio;
        },
        opacity: Easycanvas.transition.pendulum(0.8, 1, 1000).loop(),
        locate: 'lt',
    },
});
```

由于不管血量如何变化，球距离左侧的位置是固定的，所以tx、sx是定值。tx的值是根据底UI测量出来的常量，sx是0是为了从源图片的最左侧开始绘制。

我们让当前血量与最大血量的比值为hpRatio，那么hpRatio为1的时候，血量充满。这时，不需要对源图片进行裁剪，我们绘制完整高度的血球。因此绘制的高度与hpRatio成正比。

而血量少的时候，我们应该从源图片的中间开始，将中部至底部的部分绘制上去。所以hpRatio越小，裁剪起点sy越大。并且y方向裁剪的起点sy与裁剪的高度sh存在关系：sy+sh=90。同样，hpRatio越小代表血量越少，这时绘制起点越向下。

至于opacity，我们让他从0.8到1进行缓慢的循环好了。这样可以给玩家一种血球“流淌”的感觉。（假如我们有多张图片组成的动画，让他们轮播会更加逼真。）

至此，完成了球形血条的开发。视图完全由数据驱动，每当血量更改时，我们算出新的hpRatio，血球就会随之更新。仍然是从数据到视图的单向数据流，这样可以**保证视图展示效果只由数值驱动，便于后续的扩展**。例如“玩家喝药补充血量”就不需要关心这个球形血条应该如何变化，只需要和数据进行关联即可。

#### 背包（玩家身上物品）

背包涉及了极其复杂的交互，主要的几点：

* 视图与物品Array的绑定。物品数据更新时，视图需要更新。这是最基础的功能。

* 每一个物品有非常复杂的事件。双击物品可以使用。单击物品后，物品跟随鼠标移动，此时：

    如果点击地面，需要将物品丢弃到地上（其实是向服务端发送丢弃物品请求）；如果点击人物装备栏的一个槽，那么可以穿戴或者替换装备；如果点击的是仓库里的一个槽，事件又变成了存储物品；如果点击背包，那么可能是放回物品，也可能是交换两个物品的位置……还有很多很多情况。

* 背包是可以拖动到任何地方的、可以和其它类似背包一样的“对话框UI”共存的。那么势必出现多个类似背包这样的对话框之间的层级计算的关系。我把背包对话框拖拽到人物对话框上，那么背包的z-index大一些。如果这时点了一下人物对话框，那么肯定人物对话框的z-index要更高一些。假如这时又弹出了一个NPC对话框呢？

* 在热血传奇游戏中，我把背包拖到任何地方，这时打开仓库，那么系统会自动进行排列：仓库在左出现，背包立刻移动到右侧，方便玩家操作。涉及到一些算法，让玩家感到这些对话框是“智能”的。

Warning，前方高能预警。

玩家可能还会这么操作：

* 打开背包，然后左键点击地面，人物开始奔跑。玩家的鼠标动来动去，控制人物在地图上奔跑。然后鼠标就动到背包里了，停留在某一个物品上，这时抬起左键，（@*（#）¥……@（#@#！

* 假如数字1对应了一个技能，玩家拖拽背包的时候，突然对着背包里的某瓶无辜的药水按了一下技能（就算玩家傻，至少要保证我们的js不报错）。

* 某个几百字也无法描述清楚的case，此处省略。

开始写码。首先肯定要有一个背包容器：

```
var $dialogPack = UI.add({
    name: 'pack',
    content: {
        img: pack,
    },
    style: {
        tw: pack.width, th: pack.height,
        locate: 'lt',
        zIndex: 1,
    },
    drag: {
        dragable: true,
    },
    events: {
        eIndex: function () {
            return this.style.zIndex;
        },
        mousedown: function () {
            $this.style.zIndex = ++dialogs.currentMaxZIndex;
            return true;
        },
    }
});
```

style没什么好多说的，zIndex我们先随便写个1上去.后面的drag是Easycanvas提供的拖拽API，也没什么好多说的。事件的eIndex（Easycanvas用来管理事件触发顺序的索引，event-zIndex）需要和zIndex同步，毕竟玩家看到哪个对话框在上面，哪个对话框肯定先捕获到事件。

但是，我们需要给mousedown绑定一个事件：当玩家点击了这个对话框时，把它的zIndex提到当前所有对话框中的最高。我们让所有对话框都从一个公共的dialogs模块里获取“当前最大zIndex”。每次设置之后，最大zIndex自增1，以供下一个对话框使用。

容器先这样，下面开始填充内容。我们让背包的Array为global.pack，用一个for循环来为40个格子填充物品，索引为i：

```
$dialogPack.add({
    name: 'pack_' + i,
    content: {
        img: function () {
            if (!global.pack[i]) {
                return; // 第i个格子没有物品，就不渲染
            }
            return Easycanvas.imgLoader(global.pack[i].image);
        },
    },
    style: {
        tw: 30, th: 30,
        tx: function () {
            return 40 + i % 8 * 36;
        },
        ty: function () {
            return 31 + Math.floor(i / 8) * 32;
        },
        locate: 'center',
    },
    events: {
        mousemove: function (e) {
            if (global.pack[i]) {
                // equipDetail模块负责展示鼠标指向物品的浮层
                equipDetail.show(global.pack[i], e);
                return !global.hanging.active;
            }
            return false;
        },
        mouseout: function () {
            // 关闭浮层
            equipDetail.hide();
            return true;
        },
        click: function () {
            // 把点了什么物品告诉hang模块
            hang.start({
                $sprite: this,
                type: 'pack',
                index: i,
            });
            return true;
        },
        dblclick: function (e) {
            bottomHang.cancel();
            equipDetail.hide();

            useItem(i);

            return true;
        }
    }
});
```

由于每时每刻背包都可能发生变化，这里的img是一个function，动态return出结果。注：我写demo测试了一下，执行`1`和`(function () {return 1;})()`消耗性能的差异很小，可以忽略。

style里对40个物品进行8x5的排列，40、31、32这些数字是从背包的素材图里量出来的。每个格子的大小为30x30，热血传奇还有6个快捷物品栏（挂在底UI上），也用类似的方法添加，此处省略。但是需要注意：**不能省去每个格子的style里的宽高，因为当img为空时，也需要有一个对象存在面积，这样才能捕捉到事件**。如果不写明宽高，那么点击没有物品的格子将不触发任何事件。我们把一个物品放到空格子上，是需要这个空格子来捕获事件的。

对每个格子，当鼠标移入的时候，如果这个格子存在物品，那么需要展示物品的信息浮层。如果点击了物品，需要让物品的图片跟随鼠标移动（玩家拿起了物品）。这两块逻辑比较复杂，我们写单独的模块来负责。

双击一个格子，那么要做3件事：隐藏信息浮层、取消拿起物品、使用物品（发送请求给服务端）。在热血传奇游戏中，是允许玩家手里拿着物品A，然后双击物品B的（但是不能拿着A使用A，因为拿起A之后就点不到A了）。如果要做到完全一致的话，可以去掉`bottomHang.cancel`这一句，同时增加“点击格子时，如果格子里的物品已经拿在手上，那么无法使用这个物品”的逻辑。

这块没有太多的技术含量，只要模块抽离干净，就只剩下码代码写逻辑，不再赘述。

接下来我们开始hang模块，实现“玩家单击拿起背包里的物品A、单击另一个物品B，交换两个物品的位置”。首先要明确一点，从代码的角度说，**“把一个物品放到一个空格子”和“交换两个物品的位置”没有任何区别**，因为前者可以看成物品和空格子的交换。我们只需要把两个物品格子的索引i和j传递给服务端就好。

大概的逻辑如下：

```
// hang.js

const hang = {};

hang.isHanging = false;
hang.index = -1;
hang.lastType = '';
hang.$view = UI.add({
    name: 'hangView',
    style: {},
    zIndex: Number.MAX_SAFE_INTEGER // 多写几个9也行 
});

hang.start = function ({$sprite, type, index}) {
    if (!this.isHanging) {
        this.isHanging = true;
        this.index = index;
        this.lastType = type;
        this.$view.content.img = $sprite.content.img;
        this.$view.style = {
            tx: () => global.mouse.x, // 把鼠标坐标记录到这里的逻辑不赘述
            ty: () => global.mouse.y,
        };
    } else {
        // 这里只列出上一次点击和本次点击都来自背包的场景
        if (type === 'pack' && this.lastType === 'pack') {
            this.isHanging = false;
            // 假设toServer是发送socket消息给服务端的一个方法
            toServer('PACK_CHANGE', hang.index, index);
        }
    }
};

hang.cancel = function () {
    this.isHanging = false;
    delete this.$view.content.img;
};

export default hang;
```

首先，hang模块拥有一个挂在UI层的对象$view。当点击了背包中的一个物品时，把这个物品的img传递过来展示，同时让这个$view跟随鼠标指针。（当然，这时还需要隐藏背包中的那个物品，此处不赘述。）

当调用了cancel后，干掉这个$view里面的img即可（同时也干掉刚才说的“隐藏背包中的那个物品”的没有赘述的逻辑）。这样就实现了点击左键，“拾起物品”的功能。如果已经拾起了一个物品，就会调用toServer方法，向服务端发送2个物品的索引。

而服务端要做的是，校验玩家登录态，然后对背包的array做一下`array[i]=[array[j], array[j]=array[i]][0]`（其实就是第i和第j的元素交换，之前看到别人的写法比较巧妙，拿来用了）。（当然，如果是对快捷栏进行操作，还要判断一下物品类型，因为只有药品和卷轴可以放到这几个位置。此处不再赘述。）

最后，服务端将新的array推送给客户端，客户端更新一下即可。看起来大功告成了？

并没有！如果存在网络延迟，那么很可能出现这样的情况：玩家想要交换物品A和B的位置，然后丢弃物品B。但是由于网络问题，交换还没完成，丢弃指令已经发出了。于是玩家把物品A扔了出去。也许物品A是一个价值连城的宝物。

如何避免这样的case呢？首先，玩家要丢什么东西，是根据“背包中物品的图片”来进行识别的。玩家一定不能接受的是，选择一个物品B，丢出去之后，就变成物品A了。哪怕丢弃失败，重新丢一次，也比错误的执行要好。

所以，我们需要通过物品的ID来解决这个问题。玩家丢弃物品的时候，我们记录下“跟随鼠标运动的那个物品的ID”并发给服务端，这样才可以确保**即使客户端渲染物品列表的时候，即使由于延迟导致了索引顺序错误，玩家也不会误操作到另一个物品**。当然，更保险的做法是带着索引和物品ID，服务端再做一次校验。

这样，我们可以在玩家操作了之后，立刻更新客户端的array，当服务端响应成功之后，再返回新的array给客户端（当然也可以只返回变化的部分或者操作的结果，来节约传输数据的大小）。当然理想情况下这2个array就是相同的，如果不同的话，我们用服务端的array去替换客户端的array。一些游戏中由于网络较差，导致用户的行为被撤销，也是同样的原因。

这样，hang模块就实现了背包中2个物品的交换。至于背包和其它对话框的联动，例如把背包中的图频放到人物的装备槽，可以通过对hang进行逻辑的补充实现。

至于展示物品信息的那个浮层，逻辑和上面类似，此处也不再赘述。而刚才提到的一些问题，例如对着背包放技能，将在后续专门的部分介绍。

#### 人物

（ing）