## Préselection modèle
Dur de comparer directement ceux qui peuvent être mis sur TRT et les autres il faudra si possible tester.

### Depuis PyTorch
| Modèle | Acc@1 | Params | GFLOPS | Remarque |
|--------|---------|---------|----------|------------|
| EfficientNet_B0 | 77.692 | 5.3M | 0.39 | Bonne accuracy pour de très bonne performance |
| EfficientNet_B3 | 82.008 | 12.2M | 1.83 | On va chercher encore plus d'accuracy en sacrifiant un peu les performances sans pour autant que ça gicle dans les décors ( les autres versions sont possiblement utilisable à fine tune suivant les résultats entre ces deux versions de EfficientNet) |
| MobileNet_V3_Large | 75.274 | 5.5M | 0.22 | La meilleur performance que j'ai pu trouver en restant avec aune accuracy au dessus de 75 |

Peut être intéressant sinon : MNASNet, ShuffleNet

### Avec Torch2TRT
| Modèle | Acc@1 | Params | GFLOPS | Remarque |
|--------|---------|---------|----------|------------|
|SqueezeNet1_1 | 58.178 | 1.2M | 0.35 | Les performance une fois mis sur TRT sont aberrantes mais l'accuracy laisse à désirer |
| ResNet18 | 69.758 | 11.7M | 1.81 | Performance très correcte une fois sur TRT mais accuracy toujours pas terrible |


