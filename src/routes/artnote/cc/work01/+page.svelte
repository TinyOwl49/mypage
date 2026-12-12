<script lang="ts">
    import { P5Canvas } from "svelte-p5";
    import type p5 from "p5";

    const sketch1 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.stroke();
            p.fill(0, 127, 255, 127);
            p.background(0);

            let x = 0;
            let y = 0;
            let w = p.width;
            let h = p.height;

            for (let i = 0; i < 32; i++) {
                p.rect(x, y, w, h);
                p.rect(x + w, y + h, w, h);
                w /= 2;
                h /= 2;
            }
        };
    };

    const sketch2 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.stroke();
            p.fill(0, 127, 255, 100);
            p.background(0);

            let x = p.width / 4;
            let y = p.height / 2;
            let diameter = p.width / 2;

            for (let i = 0; i < 32; i++) {
                p.ellipse(x, y, diameter);
                p.ellipse(x + diameter, y, diameter);
                x /= 2;
                diameter /= 2;
            }
        };
    };

    const sketch3 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.background(0);
            p.noStroke();
            p.fill(0, 127, 255, 30);
            let diameter = p.width / 2;
            p.translate(p.width / 2, p.height / 2);
            p.rotate(p.PI / 4);
            for (let i = 0; i < 256; i++) {
                p.ellipse(diameter / -2, 0, diameter);
                p.ellipse(diameter / 2, 0, diameter);
                diameter = diameter / 1.05;
                p.rotate(p.PI / 24);
            }
        };
    };

    const sketch4 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.background(0);
            p.noStroke();
            for (let i = 0; i < 100; i++) {
                p.fill(
                    p.random(0, 127),
                    p.random(0, 255),
                    p.random(127, 255),
                    127,
                );
                p.circle(
                    p.random(p.width),
                    p.random(p.height),
                    p.random(10, 120),
                );
            }
        };
    };

    const sketch5 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.background(0);
            p.noStroke();
            p.rectMode(p.CENTER);

            for (let i = 0; i < 100; i++) {
                p.fill(p.random(127, 255), p.random(0, 127), p.random(0, 127));
                p.rect(
                    p.random(p.width / 2, p.width),
                    p.random(p.height),
                    p.random(10, 150),
                    p.random(10, 150),
                );
            }
            for (let i = 0; i < 100; i++) {
                p.fill(p.random(0, 255), p.random(0, 255), p.random(0, 255));
                p.rect(
                    p.random(p.width / 2),
                    p.random(p.height),
                    p.random(10, 150),
                    p.random(10, 150),
                );
            }
        };
    };

    const sketch6 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 400);
            p.background(0);
            p.noStroke();

            for (let i = 0; i < 100; i++) {
                const x = p.random(p.width);
                const y = p.random(p.height);
                const diameter = p.map(y, 0, p.height, 120, 10);
                p.fill(
                    p.random(0, 127),
                    p.random(0, 255),
                    p.random(127, 255),
                    127,
                );
                p.circle(x, y, diameter);
            }
        };
        p.setup = () => {
            p.createCanvas(800, 600);
            p.background(0);
            p.noStroke();
            p.rectMode(p.CENTER);

            for (let i = 0; i < 400; i++) {
                const x = p.random(p.width / 2);
                const y = p.random(p.height);
                const diameter = p.map(y, 0, p.height, 60, 5);
                p.fill(
                    p.random(0, 127),
                    p.random(0, 255),
                    p.random(127, 255),
                    127,
                );
                p.circle(x, y, diameter);
            }

            for (let i = 0; i < 400; i++) {
                const x = p.random(p.width / 2, p.width);
                const y = p.random(p.height);
                const diameter = p.map(y, 0, p.height, 5, 60);
                p.fill(
                    p.random(127, 255),
                    p.random(0, 255),
                    p.random(0, 31),
                    127,
                );
                p.rect(x, y, diameter);
            }
        };
    };

    const sketch7 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 600);
            p.noStroke();
            p.rectMode(p.CENTER);
            p.background(0);

            for (let i = 0; i < 400; i++) {
                const x = p.randomGaussian(p.width / 2, p.width / 6);
                const y = p.random(p.height);
                const diameter = p.map(y, 0, p.height, 5, 60);

                p.fill(
                    p.random(127, 255),
                    p.random(0, 255),
                    p.random(0, 31),
                    127,
                );
                p.rect(x, y, diameter);
            }
        };
    };

    const sketch8 = (p: p5) => {
        p.setup = () => {
            p.createCanvas(800, 600);
            p.pixelDensity(4); // 高画質化
            p.noStroke();
            p.rectMode(p.CENTER);
            p.background(0);

            for (let i = 0; i < 400; i++) {
                const x = p.random(p.width);
                const y = p.random(0, p.height / 2);
                // 細くする
                const diameter = p.pow(p.random(), 4) * (8 - 1) + 1;
                p.fill(
                    p.random(0, 127),
                    p.random(0, 255),
                    p.random(127, 255),
                    127,
                );
                p.circle(x, y, diameter);
            }

            for (let i = 0; i < 700; i++) {
                const y = (p.pow(p.random(), 3) * p.height) / 2 + p.height / 2;
                const x = p.randomGaussian(
                    p.width / 2,
                    p.height ** 2.5 / y ** 2,
                );
                const diameter =
                    p.pow(p.map(y, p.height / 2, p.height, 0, 1), 1.5) *
                        (10 - 3) +
                    3;
                p.fill(240, 230, 140, 127);
                p.rect(x, y, diameter);
            }

            for (let i = 0; i < 2000; i++) {
                const x = p.randomGaussian(p.width / 2, p.width / 6);
                const y =
                    (1.4 * (p.pow(p.random(), 3) * p.height)) / 2 +
                    p.height / 2;
                const diameter =
                    p.pow(p.map(y, p.height / 2, p.height, 0, 1), 1.5) *
                        (10 - 3) +
                    3;
                p.fill(
                    p.random(127, 255),
                    p.random(0, 255),
                    p.random(0, 31),
                    127,
                );
                p.rect(x, y, diameter);
            }

            const ctx = p.drawingContext as CanvasRenderingContext2D;
            ctx.shadowBlur = 40;
            ctx.shadowColor = "rgba(240, 230, 140, 1)";

            p.fill(240, 230, 140, 200);
            p.circle(p.width / 2, p.height / 4, 50);
            ctx.shadowBlur = 0;
            p.fill(0, 230);
            p.circle(p.width / 2 - 10, p.height / 4, 54);
        };

        p.keyPressed = () => {
            if (p.key === "s") {
                p.saveCanvas("sketch8", "png");
            }
        };
    };

    const sketch9 = (p: p5) => {
        let xList: number[] = [];
        let yList: number[] = [];
        let diameterList: number[] = [];
        let colorlist: number[][] = [];
        p.setup = () => {
            p.createCanvas(800, 600);
            p.pixelDensity(4); // 高画質化
            p.noStroke();
            p.rectMode(p.CENTER);
            p.frameRate(10);

            const R = p.sqrt((p.height ** 2 + p.width ** 2) / 4);
            for (let i = 0; i < 1600; i++) {
                const x = p.random(-R, R);
                const y = p.random(-R, R);
                const diameter = p.pow(p.random(), 4) * (12 - 4) + 4;
                xList.push(x);
                yList.push(y);
                diameterList.push(diameter);
                colorlist.push([
                    p.random(0, 127),
                    p.random(0, 255),
                    p.random(127, 255),
                ]);
            }
        };
        let theta = 0;
        p.draw = () => {
            p.background(0);

            const a = theta * p.PI;
            const cx = p.width / 2;
            const cy = p.height / 2;
            const moonX = cx - (p.height / 4) * p.sin(a);
            const moonY = cy + (p.height / 3) * p.cos(a);
            // 月の高さ
            const height01 = p.map(moonY, cy, cy - p.height / 3, 0, 1, true);

            p.push();

            p.translate(cx, cy);
            p.rotate(a);

            for (let i = 0; i < 1600; i++) {
                const x = xList[i];
                const y = yList[i];
                const diameter = diameterList[i] * p.noise(x, y, theta * 70);
                p.fill(colorlist[i][0], colorlist[i][1], colorlist[i][2], 127);
                p.circle(x, y, diameter);
            }

            const ctx = p.drawingContext as CanvasRenderingContext2D;
            ctx.shadowBlur = 40;
            ctx.shadowColor = "rgba(240, 230, 140, 1)";

            p.fill(240, 230, 140, 200);
            p.circle(0, p.height / 4, 50);
            ctx.shadowBlur = 0;
            p.fill(0, 230);
            p.circle(-10, p.height / 4, 54);

            p.pop();

            p.fill(0, 0, 26);
            p.rect(p.width / 2, (p.height * 3) / 4, p.width, p.height / 2);

            const num = 600 * height01;
            for (let i = 0; i < num; i++) {
                const y = (p.pow(p.random(), 3) * p.height) / 2 + p.height / 2;
                // 細くする
                const x = p.randomGaussian(moonX, p.height ** 2.5 / y ** 2);
                const diameter =
                    p.pow(p.map(y, p.height / 2, p.height, 0, 1), 1.5) *
                        (10 - 3) +
                    3;
                p.fill(240, 230, 140, 127);
                p.rect(x, y, diameter);
            }

            const num2 = 1600 * height01;
            for (let i = 0; i < num2; i++) {
                const x = p.randomGaussian(moonX, p.width / 6);
                const y =
                    (1.4 * (p.pow(p.random(), 3) * p.height)) / 2 +
                    p.height / 2;
                const diameter =
                    p.pow(p.map(y, p.height / 2, p.height, 0, 1), 1.5) *
                        (10 - 3) +
                    3;
                p.fill(
                    p.random(127, 255),
                    p.random(0, 255),
                    p.random(0, 31),
                    127,
                );
                p.rect(x, y, diameter);
            }
            for (let i = 0; i < 400; i++) {
                const x = p.randomGaussian(p.width / 2, p.width / 6);
                const y =
                    (1.4 * (p.pow(p.random(), 3) * p.height)) / 2 +
                    p.height / 2;
                const diameter =
                    p.pow(p.map(y, p.height / 2, p.height, 0, 1), 1.5) *
                        (10 - 3) +
                    3;
                p.fill(
                    p.random(127, 255),
                    p.random(0, 255),
                    p.random(0, 31),
                    127,
                );
                p.rect(x, y, diameter);
            }

            theta += 0.003;
        };
    };
</script>

<h1>Study</h1>

<span style="width: 800px;">
    <p style="color: #aaa">2026/12/12</p>
    こちらで学びました。 <br />
    <a href="https://yoppa.org/sfc-design26/03_sfc-design-web.html">
        SFC – デザインとプログラミング2026 反復と乱数
    </a>
</span>

<br /><br />

<P5Canvas sketch={sketch1} />
<P5Canvas sketch={sketch2} />
<P5Canvas sketch={sketch3} />
<P5Canvas sketch={sketch4} />
<P5Canvas sketch={sketch5} />
<P5Canvas sketch={sketch6} />

<br /><br />

<h1>My works</h1>

<P5Canvas sketch={sketch7} />
<P5Canvas sketch={sketch8} />
<P5Canvas sketch={sketch9} />
