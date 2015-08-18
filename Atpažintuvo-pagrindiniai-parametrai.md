
Norint kad atpažintų tariamas frazes su mikrofonu atžpažintuvo komanda turi atrodyti taip
```
<KELIAS_IKI_SPHINX>\pocketsphinx_continuous.exe -hmm <KELIAS_IKI_DIREKTORIJOS> -jsgf <KELIAS_IKI_BYLOS> -dict <KELIAS_IKI_BYLOS> -inmic yes
```

| Parametras | Paaiškinimas |
| ------------- |:-------------:| 
| -hmm \<KELIAS_IKI_DIREKTORIJOS\>| kelias iki direktorijos kurioje saugomas akustinis modelis |
| -jsgf \<KELIAS_IKI_BYLOS\>| atpažinimo variklio gramatika |
| -dict \<KELIAS_IKI_BYLOS\>| atpažinimo variklio žodynas |
| -inmic yes | atpažinti tiesiai iš mikrofono |

Sužinoti visus parametrus paleiskit paleidžiamąją bylą: pocketsphinx_continuous.exe
