# A tesztek futtatása

A tesztek futtatásához futtasd a következő parancsot a feladat könyvtárában:

```bash
$ julia runtests.jl
```

Ha több szálon szeretnéd futtatni (a Párhuzamos betűgyakoriság feladatnál kötelező, a többi feladatnál opcionális), futtasd ezt:

```bash
julia -t auto runtests.jl
```

Az `auto` forma a számítógéped összes magját használja.
