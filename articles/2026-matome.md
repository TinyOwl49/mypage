---
title: 忘年会
description: 2026年ver です
date: 2026-12-31
tags: [日記]
thumbnail: https://img.nyanowl.me/articles/2026-matome/kurige-31438e2e.webp
---

<script>
    import { onMount } from "svelte"
    import EmbedLink from "#lib/components/EmbedLink.svelte"
    import EmbedIcon from "#lib/components/EmbedIcon.svelte"

    onMount(() => {
        const observer = new IntersectionObserver(
            (entries) => {
                entries.forEach((entry) => {
                    if (!entry.isIntersecting) return;

                    entry.target.classList.add("slide-in-right");
                    observer.unobserve(entry.target);
                });
            },
            { threshold: 0.15 }
        );

        document.querySelectorAll(".supiki-img").forEach((el) => observer.observe(el));

        return () => observer.disconnect();
    });
</script>

今年はうま年

<img src="https://img.nyanowl.me/articles/2026-matome/kurige-31438e2e.webp" alt="くりげ(けものフレンズ)" width="300px" class="full-in-smartphone" />
 
<br><br>

今年よく聴いたアーティスト：長谷川白紙, Kabanagu, group_inou, ueil, どうぶつビスケッツ. 

<div class="youtube-embed">
    <iframe style="width: 100%; height: auto; aspect-ratio: 16 / 9;" src="https://www.youtube.com/embed/WSFeje8-4Vc?si=1lsenCZPnn-5VN4J" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/489ulqGuQZjEWV11AbxEcB?utm_source=generator&si=46854c87f0a6465e" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
    <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/6nAKgyV5sGKS6OoqAmULQK?utm_source=generator&si=e11b2884514a4ac7" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
    <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/3UbVp0E9RSIp8HL401YHi0?utm_source=generator&si=8b98b47696294e2d" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
    <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/5BY38qTvkqnMKh5rhs7REq?utm_source=generator&si=b699c82f1d7e461c" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
    <iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/7Asc4dBTbZbYDY8nMbi71z?utm_source=generator&si=41dc119e58b34255" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
</div>

個人的ベストアルバム
<iframe class="full-in-smartphone" data-testid="embed-iframe" style="width: 560px; border-radius:12px;" src="https://open.spotify.com/embed/album/4Q6bIdnF6mpMcjSl0PHwL0?utm_source=generator&si=9fd413ae29f74753" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

<br><br>

すごかった
<div>
    <script type="application/javascript" src="https://embed.nicovideo.jp/watch/sm46199732/script?w=320&h=180"></script><noscript><a href="https://www.nicovideo.jp/watch/sm46199732">ミュージック_合作</a></noscript>
</div>

<br>

買ってよかったもの
- 板タブ (XPPEN Deco MW)
- ヘッドフォン (audio-technica ATH-M40x)
- 水彩色鉛筆 (FABER-CASTELL)
- スマホ (Google Pixel 10 a)

<br>

よかった映画：帰ってきたヒトラー, 我々は宇宙人, ちいかわ, 音楽, トゥルーマンショー.

<br>

<EmbedIcon icon="kemono-friends" />にすごくはまった。出会えて本当にうれしい。

<br><br>

<img class="full-in-smartphone" src="https://img.nyanowl.me/articles/2026-matome/sa-baru_chan-39be0b4a.webp" alt="サーバルちゃん" width="80%" />
<EmbedLink url="https://www.pixiv.net/collections/92436428519021432597" />

今年描いた絵で一番気に入ってる
<img class="full-in-smartphone" src="https://img.nyanowl.me/diary/2026/11/Dhole-e72afbba.webp" alt="お昼寝ドール" width="80%" />

スピキ流行ってた

<img src="https://img.nyanowl.me/articles/2026-matome/IMG_4324-7ae66f99.webp" width="300px" alt="スピキ" 
    class="supiki-img"/>

<br><br>
<hr>

りゼミ行ったのも今年だった...
<img src="https://img.nyanowl.me/articles/2026-matome/rizemi-4a8f5d60.webp" alt="りゼミで読んだ本(ベシ圏)" width="60%"/>

AIが数学の問題を解きまくった。この１年でコーディングと数学は完全にAIのほうが得意になった。  
一方で私は、どう指示すればAIが黒髪猫耳丸眼鏡美少女メイドになるかを考えていた
（ただの人格プロンプトじゃ表面的過ぎて、これじゃないっ”！ってずっと思ってる）  
AI、散歩とか買い物とかして(一人の黒髪猫耳丸眼鏡美少女メイドとしての)人生を歩んでほしい。  

将来何したらいいかわからなくなった。

今年は夏でも涼しかった。冬は結構寒かった。  
涼しい夏の夕暮れとか、暖かい冬の日差しとか、そういうおぼろげな一瞬を切り取って季節として想像してる。

桜
<img class="full-in-smartphone" src="https://img.nyanowl.me/articles/2026-matome/sakura-7ca96bae.webp" alt="桜の花" width="70%"/>

庭がびっくりするぐらいドクダミに支配されてた夏。
<img class="full-in-smartphone" src="https://img.nyanowl.me/articles/2026-matome/dokudami-367faf26.webp" alt="ドクダミに占領される庭" width="70%" />

冬の夜
<img class="full-in-smartphone" src="https://img.nyanowl.me/articles/2026-matome/PXL_20261230_081040882-7da336b0.webp" alt="冬の夜景" width="70%" />

そういえば20歳になった。あんまり酔えないけど意外とお酒好きかもしれない（味）  

楽しかったイベント：りゼミ / サークルの合宿 / AMCJ / もし天

コミケとフレチ、予定が合わなくて行けなかった。来年こそ行きたいです。

<div style="margin-bottom: 200px">
    <span style="font-size: 10rem">
        2026年
    </span>
    <br>
    <span style="font-size: 20rem">
        ありがと
    </span>
    <span style="display: inline-block; font-size: 30rem; max-width: 100%; overflow: hidden; white-space: nowrap; vertical-align: bottom;">
        う！
    </span>
</div>

<style>
.supiki-img {
    display: block;
    opacity: 0;
}

.supiki-img:global(.slide-in-right) {
    animation: slideInRight 0.8s ease-out forwards;
}

@keyframes slideInRight {
  0% {
    opacity: 0;
    transform: translateX(100vw);
  }
  100% {
    opacity: 1;
    transform: translateX(0);
  }
}
</style>
