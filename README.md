# live2d-blood

Reads, moves and draws Live2D Cubism models in [Blood](https://github.com/anomalyco/blood). No Cubism SDK, no C and no Rust.

![The sample model resting, blushing, shaking its head and talking](docs/sample.png)

The picture shows the model from `sample`, drawn by `preview`.

| Package | What it does |
| --- | --- |
| `live2d` | reads moc3 3.0 to 5.0, expressions, motions and physics, and turns parameter values into meshes |
| `live2d_load` | opens a model folder from its `model3.json` |
| `live2d_gpu` | draws with Vulkan into an image |
| `vulkan`, `spirv` | the small Vulkan layer and shader writer behind it |
| `raster` | draws on the CPU, for tests and machines without a GPU |
| `sample` | makes a small model of its own, for tests and a first try |
| `preview` | draws one moment of a model to a PNG |

Not supported: moc3 from Cubism 5.3 (offscreen parts and the new blend modes), and pose files.

## Try it

Needs Blood 0.0.28, and the Vulkan loader (`libvulkan`) to build `preview`.

```sh
blood build preview.main --release -o preview-bin
./preview-bin sample /tmp/sample
./preview-bin /tmp/sample/sample.model3.json face.png 600 800 expr=Blush motion=shake at=0.4
```

Add `gpu` to draw with Vulkan. `face` shows the top third, `voice=0..1` opens the mouth and `look=X,Y` turns the head.

## Use it

```blood
Package {
    name: "app"
    caps: [.Fs, .Stdio]
    deps: [
        Dep { name: "live2d", source: .Git { url: "https://github.com/kouzen-neo/live2d-blood.git", tag: "v0.1.0", path: "live2d" } }
        Dep { name: "live2d_load", source: .Git { url: "https://github.com/kouzen-neo/live2d-blood.git", tag: "v0.1.0", path: "live2d_load" }, caps: [.Fs] }
    ]
}
```

```blood
namespace app

pub fn main() -> u8 needs { std.sys.Fs, std.sys.Stdio } {
    let model = live2d_load.open("model/sample.model3.json") catch {
        e => {
            std.sys.Stdio.eprintln(e.text)
            return 1
        }
    }
    let actor = move model.actor
    actor.wear(actor.expression("Blush"))
    actor.look_x = 0.5
    // once per frame, with the seconds since the last one
    actor.update(1.0 / 60.0)
    for m in actor.rig.order {
        let i = m.to_u64()
        let look = actor.rig.looks[i]
        std.sys.Stdio.eprintln("${actor.rig.moc.mesh_id[i]}: opacity ${look.opacity}")
    }
    0
}
```

`Actor` idles, blinks, looks, talks and plays motions by itself. To set parameters yourself, use `Rig`: change `values`, call `update`, then draw `vertices` in the order of `order`. Vertices are in model units from the origin with y up; `moc.pixels_per_unit` turns them into canvas pixels. `preview/main.blood` shows both ways to draw them.

## Tests

`blood test` needs no model and no GPU.

## License

MIT or Apache-2.0, at your option. The reader and the deformation math in `live2d/` are ported from [Ayagami](https://github.com/AyagamiDev/ayagami) and Katashiro, its fork in [Yorishiro](https://github.com/koshizuow/yorishiro); see `live2d/NOTICE`. Models have their own licenses.

"Live2D" and "Cubism" are trademarks of Live2D Inc. This project is not affiliated with Live2D Inc.
