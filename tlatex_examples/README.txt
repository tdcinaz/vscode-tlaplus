Style template experiments: specs typeset with a -style template of the same
name next to them (Foo.tla + Foo.sty). Typeset and look at one with

  bash scripts/tlatex-dev.sh typeset tlatex_examples/QueensPluscalStyle.tla
  bash scripts/tlatex-dev.sh render  tlatex_examples/QueensPluscalStyle.tla all

The dev script adds -style Foo.sty (and -shade) and puts the stock tlatex.sty
on TEXINPUTS, so a template can \RequirePackage{tlatex} and override only what
it changes. Unlike tests/fixtures/tlatex/, these are not typeset by
tlatex:check.

  QueensPluscalStyle.tla   tests/fixtures/tlatex/examples/N-Queens/QueensPluscal.tla
                           (Stephan Merz, from tlaplus/examples, MIT License),
                           unchanged except for the module name.
  QueensPluscalStyle.sty   Restyles the PlusCal algorithm: its own background
                           colour (comments stay grey) and coloured keywords.
