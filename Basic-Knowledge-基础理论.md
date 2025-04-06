这部分是基础理论，我将会主要使用中文书写，并在每段下方用可折叠块做英文翻译。

This part is about basic knowledge of vocal synthesizing. I will mainly write it by Chinese, while give English translation below each paragraph using foldable code blocks. Like this:

<details>
<summary>en</summary>

This is an example.

</details>

## 发声的方式

首先，人发声是有一些方式的，我们不讨论特殊的一些语言，比如通过咳嗽交流的。我们通常把这些发声模式分为两类——带有声带振动的发声、和不带有声带振动的发声。

（学术上可能并不这么叫），但我把带有声带振动称作“类元音”的发声。以下我们介绍“类元音”的发声：

<details>
<summary>English Version(By DeepL)</summary>

Firstly, there are some ways in which people vocalise, and we won't discuss the particular ones, such as communication through coughing. We usually divide these vocal modes into two categories - vocalisations with vocal fold vibrations, and vocalisations without vocal fold vibrations.

(Academics may not call them that), but I call vocalisations with vocal fold vibrations ‘vowel-like’ vocalisations. Below is a description of ‘vowel-like’ sounds:

</details>

### （类）元音 Vowel

物体振动的时候，还会在它的整分数分之一的长度处振动，这就是泛音。我们称发声体整体振动产生的音叫“基音”，其对应的频率就是“基频”，简记为 $`f_0`$。泛音的频率是 $`f_0`$ 的整数倍，第 $`x`$ 泛音的频率正是 $`xf_0`$。

发声动作影响了发声部位或者周围环境的形状、结构，尤其是腔体，这加强或者削弱了某些频段上的（泛）音（从 FFT 视角，其实泛音可能相互干涉产生其它频率的音，不过影响并不大，但严谨地说，加强或削弱的并不止是泛音），于是产生了一些听感上的区分，这就是“共振峰”，语音学里面通常只研究前几个（三到四个）共振峰，因为再高一点的可能并不明显了。我们记共振峰的频点为 $`f_1,f_2,\dots,`$，而其频响好像并没有什么特殊写法，我们关注的通常是它的频响曲线，不只是单独的频点。这里有一张示意图：

![共振峰示意图](https://cdn.luogu.com.cn/upload/image_hosting/moqbibd7.png)

关于一些基础知识，这里也需要做出一些说明：我们通常在说声音的大小的时候，如果是相对的，我们通常称响度，因为这更主观，而不是音量。音量是个衡量很麻烦的东西，后面的“实现 Implement”章节里面会特殊讲到。

类元音的相关知识其实就讲完了，因为这里只是一些基础的知识，关于一些特殊的发声方式可能后面会讲到，比如一些摇滚的唱腔，不过这些就已经足够分析绝大多数的包含声带振动的发声模式了。

<details>
<summary>English Version(by DeepL)</summary>

When an object vibrates, it also vibrates over an integral fraction of its length, which is called an overtone. The sound produced by the vibration of the whole body is called the ‘fundamental’, and its corresponding frequency is the ‘fundamental frequency’, abbreviated as $`f_0`$. The frequency of an overtone is an integer multiple of $`f_0`$, and the frequency of the $`x`$th overtone is $`xf_0`$.

The vocal action affects the shape and structure of the vocal area or the surroundings, especially the cavity, which strengthens or weakens (overtones) in certain frequency bands (from the FFT point of view, overtones may in fact interfere with each other to produce tones at other frequencies, though the effect is not so great, but rigorously speaking, it is not only the overtones that are strengthened or weakened), and this produces a number of auditory distinctions, which are known as This gives rise to some audible distinctions, which are called ‘resonance peaks’. In phonetics, only the first few (three or four) resonance peaks are usually studied, because the higher ones may not be obvious. We remember the frequency points of the resonance peaks as $`f_1,f_2,\dots,`$, and their frequency response doesn't seem to be written in any particular way; it's usually its frequency response curve we're concerned with, not just the individual frequency points. Here's a schematic.

A few notes about some basics that need to be made here as well: when we usually talk about the size of a sound, if it's relative, we usually call it loudness, because that's more subjective than volume. Volume is a tricky thing to measure, and will be discussed in the Implement section later.

That's all there is to know about vowel-like sounds, because this is just the basics, and there are some specific vocal patterns that will probably be covered later, such as some rock vocals, but this is enough to analyse most of the vocal patterns that involve vocal fold vibrations.

</details>

### 辅音

接下来我们来关注一下辅音，又叫子音，这个东西可比元音要麻烦地多了。因为很多辅音的发声并不依赖声带，而是一些利用例如嘴唇，牙齿之类的发声。我们把浊辅音（中文里这么叫），拆开来，其实也就是类元音发声，加上一些特殊的变化。

在详细介绍辅音之前，我们需要知道，这玩意可以和元音拆开看，这很重要！（即使是某些汉语中的整体发声音节）

辅音的发声方式是通过各种部位来阻塞气流，这也是它声音多样的原因之一。根据阻碍的方式（部位）不同，我们可以把它们分为几类：

（插一句：还有一种不错的分类方式是，浊音，和清音，这其实和简单，不过效果很差；而且以下我们更注重它们的语音学特征，而不是发声方法特征了，所以可能会把几种放在一起）

#### 爆破音

#### 擦音

这一部分其实还有塞擦音和摩擦音的区别，不过其实表现出来的现象是几乎一致的。

#### 鼻音
