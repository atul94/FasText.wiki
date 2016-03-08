Welcome to the FasText wiki!

The following code is an implementation of the ICCV 2015 paper, [FASText: Efficient Unconstrained Scene Text Detector](https://www.google.co.in/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiJmKHPr67LAhXYB44KHeRkAAkQFggcMAA&url=http%3A%2F%2Fcmp.felk.cvut.cz%2F~neumalu1%2Fneumann_iccv2015.pdf&usg=AFQjCNEwigfF4gCi1wRIVp7lwGAc8y5NKQ&sig2=2HTA22DySwA2g-Ui0YrDzw). Through this implementation we are trying to find the proof of concept of the technique used in this paper. The aim is to **__efficiently__** detect text in a scene.

1)We exploit the fact that characters(text) is made up of strokes which have ends and bends. We begin by exploiting these stroke ends and stroke bends by finding Stroke end key points(SEKs) and stroke bend key points(SBKs) as explained in the paper.

2)After finding the SEKs and SBKs we apply a non maximal suppression in a 3*3 neighborhood keeping the one with the highest contrast.

3)We find a threshold matrix for the SEKs and SBKs, then we apply a standard floodfill algorithm to colour the text part red(in our case).

Note: 1)As of now we are applying the floodfill separately for the bright points and the dark points.

**Results:**

[Result album](https://drive.google.com/folderview?id=0B4717ynAzSKOZGs0Tko5V1U0Q1U&usp=sharing)

