opam switch create tmp --empty
./configure --prefix=$(opam var prefix) --cache-file=config.cache
make -j
make INSTALL_MODE=opam install
mv ocaml-compiler-fixup.sh ocaml-variants-fixup.sh
mv ocaml-compiler.install ocaml-variants.install
opam install . --assume-built
