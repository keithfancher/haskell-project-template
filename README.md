# Haskell project template

A (mostly) sane starter template for Haskell projects, using
[Cabal](https://www.haskell.org/cabal/).

## How to use the template

Clone the repo, or just copy the files.

Make the following changes for your own project.

### Required changes:

1. Search for the term `blorp` and replace with your project name. (In the
   `blorp.cabal` file and `CHANGELOG.md`.)
2. Search for `Bob Bobberson` and replace with your own name (in the
   `blorp.cabal` file).
3. Rename `blorp.cabal` to match your project name.

### Optional changes:

1. Update fields like `copyright`, `description`, and `maintainer` if you wish
   (in the `.cabal` file).
2. Set your desired GHC version in `cabal.project`. (But note that this
   template uses `default-language: GHC2024`, which requires GHC >= `9.10.1`.
   Also note that changing GHC version can affect your `base` build
   dependency. Obviously feel free to change any of that based on your own
   needs/wants.)
3. Change your licence, if you want. (I'm a copyleft fan myself, but you do
   you!) Don't forget to change the `LICENSE` file itself as well as the
   related fields in the `.cabal` file.

## Miscellaneous recommendations

1. Use `cabal freeze` to pin your dependencies!
2. Use `cabal.project` to pin your GHC version.
3. Use [`cabal-gild`](https://github.com/tfausak/cabal-gild) to format your
   `.cabal` and `cabal.project` files. And to automatically add your modules
   to your `.cabal` file! (See FAQ item below.)
4. Use a `Makefile` to codify your build steps, testing, formatting, etc.

## FAQ

In case you were wondering...

### Why Cabal? Why not Stack?

Great question! To be honest, I *love* [Stack](https://docs.haskellstack.org/en/stable/)...
in theory. But in practice, I've had many problems with it over the years,
especially when used in combination with the [Haskell Language
Server](https://haskell-language-server.readthedocs.io/en/stable/).
Consequently, I've been (reluctantly!) migrating my projects to Cabal. (I've
documented this a bit in my [`haskell-notes.md`](https://github.com/keithfancher/haskell-notes/blob/master/haskell-notes.md#update-2026-the-stack-and-cabal-situation),
but to be honest, what's written there is only the tip of the iceberg...)

That said, this project template is heavily influenced by the default `stack
new` project template, which I think is excellent. (Basically, I merged `stack
new` and `cabal init` to make this.)

If you choose to use Stack, I don't think a project template like this is
necessary -- the Stack default(s) are already great.

### Why semver? Why not the "Haskell Package Versioning Policy"?

People actually know what [semver](https://semver.org/) is ;)

Unless you're specifically developing a Haskell package to be consumed *only*
by the Haskell community, I can't see a reason to use the confusingly-similar
but just-different-enough [Haskell PVP](https://pvp.haskell.org/). (Sorry, I
know the Haskell PVP came first. Even still.)

See their [FAQ item here](https://pvp.haskell.org/faq/#how-does-the-pvp-relate-to-semantic-versioning-semver)
for more explanation on the relationship between the two. (TL;DR: the Haskell
PVP uses two major version numbers for... some reason.)

### What about hpack?

[hpack](https://github.com/sol/hpack) is great! I love the idea of defining
packages in a file format that people have actually seen before. Also, I love
not having to [manually manage](https://github.com/haskell/cabal/issues/7016)
a giant list of modules.

That said, I've been trying to move toward the "default" Haskell packaging
experience for various reasons.

If you want to use `hpack`, I recommend simply using `stack new` to create a
new project... even if you don't want to use Stack! You'll get good defaults
and a nice `project.yaml`. Then you can just remove `stack.yaml`, create a
[`cabal.project`](https://github.com/keithfancher/haskell-project-template/blob/master/cabal.project)
file to pin your GHC version, and you're off! Just be sure to check in your
generated `.cabal` file to avoid any surprises.

### How can I avoid manually managing modules in my .cabal file if I don't use hpack?

You can use the excellent cabal-formatting tool, [cabal-gild](https://github.com/tfausak/cabal-gild)!
(It's built in to [HLS](https://haskell-language-server.readthedocs.io/en/stable/features.html#formatting),
so it's nice and accessible.)

See [the "Pragmas" section](https://github.com/tfausak/cabal-gild#pragmas) of
the `cabal-gild` README for for information on its `discover` feature, among
other things. This [blog post](https://taylor.fausak.me/2024/02/17/gild/) also
covers the feature.

(I've used `cabal-gild` on the files in this project already -- both
`blorp.cabal` and `cabal.project`.)

### What are all these warning flags?

The default `cabal init` build includes `-Wall`, but I prefer the beefier
warning list provided by `stack new`. That's where [our list of `ghc-options`](https://github.com/keithfancher/haskell-project-template/blob/master/blorp.cabal)
comes from. I won't document each option here, but [here](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/#warning-flags-for-a-safe-build)
is an old-but-still-great article that discusses most of them (and much more)!

### How did you create this template?

I started with a simple `cabal init --libandexe --tests`. Then I merged in
some changes from the default `stack new` project, factored out some
repetition with a `common` section, formatted everything with `cabal-gild`,
and made a few minor tweaks here and there.

If you're curious, you can see [the full diff](https://github.com/keithfancher/haskell-project-template/compare/572cc73...HEAD)
between the initial `cabal init` output and the current state of the template.
Though admittedly, the reformatting makes the diff a bit hard to read.
