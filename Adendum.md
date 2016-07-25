# LINKS

[Notas de emshort](http://emshort.wordpress.com/2014/05/07/inform-6l02/)

[Notas 2 de emshort](http://emshort.wordpress.com/2014/05/08/working-notes-on-updating-extensions-for-inform-6l02/)

[RAE:Modelos de conjugación verbal](http://lema.rae.es/dpd/apendices/apendice1.html#verirreg)

[Ejemplo -ER](http://www.wordreference.com/conj/EsVerbs.aspx?v=temer)



#Extensiones Compatibles
[Public Library](http://www.emshort.com/pl/)

[Directorio Manual](http://www.emshort.com/pl/payloads/)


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