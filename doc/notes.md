# Notes Projet GPU
> Jeanmonod Joel, Sottile Alan, Junod Arthur

## Modèle
Sur le Robot on travaille en fp16 non pas pour la vitesse mais pour la place mémoire.

La pipeline :

```
                      TRT
Training ----> .onnx -----> .engine
                      cuda
Pytorch               TRT --- fp16  (cuda)
 fp32                Cloud
 
                  onnx_runtime
```

1. Entraînement sur Pytorch sur le serveur en fp32
1. Sortie en format en .onnx (format open des neural network)
1. TRT élimine les connections qui n'impacte pas les performance pour alléger le modèle. On peut choisir le format de sortie et on veut ici le format en fp16 (qui et du cuda concrètement).
1. Sortie finale en format .engine

Pour choisir le modèle on veut donc croiser les données sur les modèle de bases de pytorch et ceux qui peuvent être optimisé par TRT.
