# regarding list writer internals
[regarding list writer internals]: (usado en list writer internal rule response (V) )
llama internamente a `RegardingLWI()` (ListWriter.i6t), que actualiza `prior_named_list `/ `prior_named_list_gender `/ `prior_named_noun`, utilizados luego por la sustitución [verbo] .

# NOTAS Compilador

* Acelerar la compilación i6 quitando la generación del xml-debug file:


<code>
Include (-!% -~k
-) before "ICL Commands" in "Output.i6t".
</code>

* No compilar rutinas no utilizadas

<code>
Include (-!% $OMIT_UNUSED_ROUTINES=2
-) before "ICL Commands" in "Output.i6t".
</code>