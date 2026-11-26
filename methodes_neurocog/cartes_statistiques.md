---
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---
(cartes-statistiques-chapitre)=
# Cartes statistiques

## Objectifs

Dans ce chapitre, il sera question de l'utilisation du modèle de régression pour générer des cartes statistiques cérébrales de groupe. Les statistiques de groupe permettent de combiner les mesures du cerveau de plusieurs individus et ainsi de contraster des groupes (ex. groupe de personnes jeunes et groupe de personnes âgées) ou bien de tester l'association avec une variable continue (ex. l'âge).

Les objectifs spécifiques du cours portent sur les concepts suivants :
 * la régression linéaire,
 * le modèle linéaire général,
 * tests statistiques.

## Régression linéaire

### Variables
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
# Importer les librairies
import numpy as np
import matplotlib.pyplot as plt
from nilearn import datasets
from nilearn.maskers import NiftiSpheresMasker
from nilearn.image import resample_to_img

# Charger les données
n_subjects = 100
oasis_dataset = datasets.fetch_oasis_vbm(n_subjects=n_subjects)
gray_matter_map_filenames = oasis_dataset.gray_matter_maps
age = oasis_dataset.ext_vars['age'].astype(float)

# Masque du cerveau: on ne teste que les voxels à l'intérieur de la tête
brain_mask = resample_to_img(
    datasets.load_mni152_brain_mask(resolution=2), gray_matter_map_filenames[0],
    interpolation="nearest", force_resample=True, copy_header=True)

# Conversion des données en pandas dataframe
# Deux voxels intéressants ont été sélectionnés
import pandas as pd
coords = np.array([[ 29.,  10.,   4.], [-19.,   8., -11.]])
colors = ['blue', 'olive']

masker = NiftiSpheresMasker(coords)
gm = masker.fit_transform(gray_matter_map_filenames)
subject_label = [f'sub-{num}' for num in range(n_subjects)]
df = pd.DataFrame({
    "subject_label": subject_label,
    "age": age,
    "sexe": oasis_dataset.ext_vars['mf'].map({'F': 'femme', 'M': 'homme'}),
    "MG1": gm[:, 0],
    "MG2": gm[:, 1]
    })

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 14))

for i in range(0, 6):        
    nx = np.floor_divide(i, 3)
    ny = np.remainder(i, 3)
    ax = plt.subplot2grid((2, 5), (nx, ny), colspan=1)
    roi_img = plotting.plot_anat(
        gray_matter_map_filenames[i], cut_coords=[coords[nx][2]], figure=fig,
        axes=ax, display_mode='z', colorbar=False)
    roi_img.add_markers([coords[nx]], colors[nx], 100)

sns.set_theme(style="darkgrid")
ax = plt.subplot2grid((2, 5), (0, 3), colspan=2)
sns.histplot(
    df["MG1"], ax=ax, binwidth=0.05, binrange=[0, 1], stat='frequency')

ax = plt.subplot2grid((2, 5), (1, 3), colspan=2)
sns.histplot(
    df["MG2"], ax=ax, binwidth=0.05, binrange=[0, 1], stat='frequency')

fig.savefig(
  "cartes_statistiques/vbm-distribution-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)
```
```{figure} cartes_statistiques/vbm-distribution-fig.png
---
name: vbm-distribution-fig
width: 800px
---
La position de deux voxels (illustrée à l'aide d'un cercle bleu (haut) et d'un cercle olive (bas)) est ici superposée sur des cartes de densité de matière grise pour différents sujets du jeu de données OASIS ([Marcus et al., 2010](https://hdl.handle.net/10.1162%2Fjocn.2009.21407)). À droite, un histogramme représente la distribution de la densité de matière grise pour le voxel correspondant, à travers un échantillon de 100 sujets. Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_oasis.html#sphx-glr-auto-examples-05-glm-second-level-plot-oasis-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
Les concepts présentés dans ce chapitre s’appliquent à la plupart des modalités d'imagerie vues dans le cours de façon plus ou moins identique. Afin de rendre les choses un peu plus concrètes, nous allons ici nous intéresser à une analyse morphométrique de type VBM (IRM structurelle), présentée dans la section {ref}`VBM <morphometrie-vbm>` du chapitre sur la morphométrie. Cette analyse utilise le jeu de données OASIS ([Marcus et al., 2010](https://hdl.handle.net/10.1162%2Fjocn.2009.21407)). Des cartes de densité de matière grise pour les données OASIS sont disponibles via la librairie [nilearn](https://nilearn.github.io/modules/generated/nilearn.datasets.fetch_oasis_vbm.html). Pour chaque voxel, on dispose d'une mesure locale de densité de matière grise qui varie entre 0 et 1. Comme toutes les images des 100 participants OASIS utilisés dans cet exemple ont été recalées dans un même espace stéréotaxique, chaque voxel est associé à une série de 100 mesures. Il s'agit de notre **variable dépendante**. On va par la suite chercher à expliquer les variations de cette mesure à travers les sujets à l'aide d'autres variables, appelées les **prédicteurs**. Pour notre exemple, nous allons démarrer avec l'âge des participants qui varie ici de 18 ans à 90 ans.

### Modèle linéaire
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
# On réorganise le DataFrame pour utiliser seaborn
df2 = df.melt(id_vars=["age", "sexe"], value_vars=["MG1", "MG2"], value_name="MG")
fig = sns.lmplot(x="age", y="MG", data=df2, col='variable',
           ci=None, scatter_kws={"s": 50, "alpha": 1})
fig.set_titles("{col_name}")
fig.set_axis_labels("âge", "MG")

fig.fig.savefig(
  "cartes_statistiques/regression-vbm-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)
```
```{figure} cartes_statistiques/regression-vbm-fig.png
---
name: regression-vbm-fig
width: 800px
---
Exemple de régression linéaire où la variable dépendante est la densité de matière grise pour un voxel et le prédicteur est l'âge. Les valeurs de densité de matière grise proviennent de 100 sujets de la base de données OASIS ([Marcus et al., 2010](https://hdl.handle.net/10.1162%2Fjocn.2009.21407)). Les deux voxels utilisés ici sont les mêmes que ceux représentés dans la {numref}`vbm-distribution-fig` (voxel bleu à gauche, voxel olive à droite). La régression linéaire est réalisée à l'aide de la libraire [seaborn](https://seaborn.pydata.org) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
Le concept soutenant le modèle de régression est une équation, ou une sorte de loi, qui va tenter de prédire la variable dépendante (ici, la densité de matière grise) à partir de prédicteurs (par exemple, l'âge). Mais contrairement à une loi physique qui tente de représenter une dépendance exacte (jusqu'à un certain degré), la présente loi ne capture qu'une fraction de la variance de notre mesure. La loi va donc incorporer un certain bruit représentant toutes les sources de variabilité que l'on ne peut pas capturer avec notre relation. La relation mathématique va prendre la forme suivante:

`densite_matiere_grise = b0 + b1 * age + e`

Où

 * `densite_matiere_grise` est la densité de matière grise mesurée pour un voxel
 * `age` est l'âge du participant de recherche
 * `b0` est une valeur constante, appelée en anglais "intercept" (l'ordonnée à l'origine). Cette valeur est identique pour tous les sujets. Elle correspond à la densité de matière grise prédite par le modèle pour `age=0`. Comme aucun participant de moins de 18 ans n'a été mesuré ici, il s'agit d'une extrapolation de la droite: `b0` est un point d'ancrage mathématique, pas une mesure de la densité de matière grise à la naissance.
 * `b1` est une autre constante qui dans cet exemple mesure la réduction de matière grise par année de vie (en moyenne sur la population).
 * `e` est un bruit de mesure qui capture toutes les variations de `densite_matiere_grise` que l'on ne peut pas expliquer avec `age`. Typiquement, on suppose que la moyenne de `e` dans la population est `0` et que la variance de `e` est identique pour tous les sujets, égale à $\sigma^2$.

On ne connaît évidemment pas les coefficients `b0` et `b1`. Il sera nécessaire d'utiliser une procédure statistique pour les `estimer`, c'est-à-dire deviner (au mieux) leurs valeurs à partir des données dont nous disposons. Par exemple, pour la région de couleur `olive` (graphe de droite dans {numref}`regression-vbm-fig`), la densité de matière grise passe d'environ `0,85` à 20 ans à environ `0,57` à 90 ans, soit une perte d'environ `0,28` en 70 ans. On perd donc environ `0,004` de densité de matière grise par an, soit `b1 ≈ -0,004`. En prolongeant la droite jusqu'à `age=0`, on obtient `b0 ≈ 0,85 + 20 × 0,004 ≈ 0,93`. En pratique, la procédure statistique va choisir les valeurs `b0` et `b1` qui minimisent la somme des carrés des résidus de la régression (méthode des **moindres carrés**):

`residus = densite_matiere_grise - b0 - b1 * age`

Une fois les coefficients `b0` et `b1` estimés, on peut tracer une droite qui représente les valeurs de densité de matière grise prédites à partir de l'âge des sujets (voir {numref}`regression-vbm-fig`). Si le modèle permet d'expliquer une partie importante de la variabilité de la variable dépendante, les points mesurés seront proches de la droite de prédiction.

### Analyse massivement univariée
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
from nilearn.glm.second_level import make_second_level_design_matrix
design_df = df[["subject_label", "age"]]
design_matrix = make_second_level_design_matrix(
    subject_label,
    design_df
    )
from nilearn.glm.second_level import SecondLevelModel
second_level_model = SecondLevelModel(smoothing_fwhm=5.0, mask_img=brain_mask)
second_level_model = second_level_model.fit(gray_matter_map_filenames,
                                            design_matrix=design_matrix)
beta0 = second_level_model.compute_contrast(second_level_contrast="intercept", output_type="effect_size")
beta1 = second_level_model.compute_contrast(second_level_contrast="age", output_type="effect_size")

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 14))

ax = plt.subplot2grid((2, 4), (0, 0), colspan=3)
roi_img = plotting.plot_stat_map(
    beta0, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, display_mode='ortho', black_bg=False, colorbar=True, title='intercept (b0)')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((2, 4), (1, 0), colspan=3)
roi_img = plotting.plot_stat_map(
    beta1, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, display_mode='ortho', black_bg=False, colorbar=True, title='effet de l\'âge (b1)')
roi_img.add_markers([coords[1]], colors[1], 100)

fig.savefig(
  "cartes_statistiques/b0-b1-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```

```{figure} cartes_statistiques/b0-b1-fig.png
---
name: b0-b1-fig
width: 600px
---
Cartes de paramètres statistiques dans une régression linéaire massivement univariée. Première ligne: intercept `b0`, deuxième ligne: effet linéaire de l'âge `b1`. Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_oasis.html#sphx-glr-auto-examples-05-glm-second-level-plot-oasis-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
Pour l'instant, nous avons utilisé un modèle de régression pour deux voxels seulement. Mais une carte VBM peut inclure des centaines de milliers de voxels. Les logiciels de neuroimagerie permettent d'effectuer systématiquement une régression linéaire pour l'ensemble des voxels, simultanément. Dans ce cas, on estime deux paramètres pour chaque voxel: `b0` (l'intercept) et `b1` (l'effet de l'âge). On va donc générer deux cartes statistiques séparées (voir {numref}`b0-b1-fig`). Dans notre exemple, on se limite aux voxels situés à l'intérieur d'un masque du cerveau, soit environ 235 000 voxels. Ces deux cartes récapitulent donc des centaines de milliers de modèles de régression différents. Comme la régression de chaque voxel est estimée séparément, sans tenir compte des autres voxels, on parle de modèle univarié. Les résultats obtenus à des voxels voisins ne sont pas indépendants pour autant: le lissage spatial des images rend leurs valeurs corrélées. L'autre option, le modèle multivarié, chercherait plutôt à combiner les valeurs obtenues à différents voxels. De plus, comme on fait un très grand nombre de régressions en même temps, on parle de régression **massivement univariée**.

```{admonition} Statistiques et multimodalité
:class: tip
:name: stats-multimodales
Le modèle de régression est appliqué à plusieurs modalités de neuroimagerie. Dans ce chapitre, il est question d'un exemple utilisant la VBM. Mais le même modèle fonctionne dès lors qu'on a une série de cartes pour différents sujets. Il pourrait par exemple être utilisé en [IRMf](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_second_level_one_sample_test.html#sphx-glr-auto-examples-05-glm-second-level-plot-second-level-one-sample-test-py) ou bien en TEP. Le même type de modèle peut aussi s'appliquer à des mesures prises sur des canaux en imagerie optique ou des mesures moyennes sur un faisceau de fibres en IRMd. Le modèle de régression est partout!
```

## Modèle linéaire général

### Variables
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
sns.set_theme(style="ticks")

# Show the joint distribution using kernel density estimation
fig = sns.jointplot(
    data=df,
    x="age", y="MG1", hue="sexe",
    kind="scatter",
)
fig.set_axis_labels("âge", "MG1")
fig.ax_joint.set_xlim(10, 100)

fig.fig.savefig(
  "cartes_statistiques/age-sexe-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)
```

```{figure} cartes_statistiques/age-sexe-fig.png
---
name: age-sexe-fig
width: 600px
---
Relation entre âge, sexe et densité de matière grise pour un voxel (le voxel de couleur bleu dans {numref}`vbm-distribution-fig`). Le graphique est réalisé à l'aide de la libraire [seaborn](https://seaborn.pydata.org) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```

L'approche de régression linéaire que l'on vient de voir est simple et puissante, mais elle est limitée à deux variables. En neurosciences humaines, on ne se trouvera généralement pas dans ce cas. On va très souvent vouloir étudier des facteurs multiples de manière conjointe. Même si la représentation du sexe des participants par une variable binaire est [très (très) simplificatrice](https://blogs.scientificamerican.com/sa-visual/visualizing-sex-as-a-spectrum/) - sans compter la diversité de l'identité de genre - nous allons quand même essayer d'intégrer le sexe (femmes vs hommes) dans notre analyse. La figure ci-dessus montre les distributions d'âge et de matière grise (pour le voxel bleu), séparées par sexe. Ce graphique suggère que la distribution de matière grise est peut-être différente entre femmes et hommes, mais cette différence pourrait également être liée à l'âge. Le modèle linéaire général nous permet d'intégrer toutes ces variables dans une seule analyse.


### Régression multiple
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
from nilearn.plotting import plot_design_matrix
# Variable indicatrice: femme = 0, homme = 1
design_df = df[["subject_label", "age"]].assign(
    sexe=(df["sexe"] == "homme").astype(float))
design_matrix = make_second_level_design_matrix(
    subject_label,
    design_df
    )
fig, ax = plt.subplots(ncols=5, figsize=(9, 12))
Y = df["MG1"].to_numpy()
columns = [("MG", Y, [0, 0.5]),
           ("Âge", design_matrix["age"].to_numpy(), [20, 80]),
           ("Sexe", design_matrix["sexe"].to_numpy(), [0, 1]),
           ("Intercept", design_matrix["intercept"].to_numpy(), [0, 1])]
for k, (title, values, ticks) in enumerate(columns):
    ax[k].plot(values, range(len(Y)))
    ax[k].set_title(title, fontsize=18)
    ax[k].set_xticks(ticks)
    ax[k].set_ylim(len(Y) - 0.5, -0.5)  # sujet 0 en haut, comme dans la matrice
    if k > 0:
        ax[k].set_yticklabels([])
ax[0].set_ylabel('# sujet', fontsize=18)
plot_design_matrix(design_matrix[["age", "sexe", "intercept"]].rename(columns={"age": "âge"}), axes=ax[4])
ax[4].set_title('Matrice\ndu modèle', fontsize=14, pad=50)
ax[4].set_ylabel('')
plt.tight_layout()

fig.savefig(
  "cartes_statistiques/design-matrix-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```
```{figure} cartes_statistiques/design-matrix-fig.png
---
name: design-matrix-fig
width: 600px
---
Variables pour une régression multiple. La variable dépendante est la densité de matière grise pour un voxel (MG, le voxel de couleur bleu dans {numref}`vbm-distribution-fig`). Les autres colonnes représentent les variations de l'âge, du sexe et de l'intercept à travers les sujets (variables prédictives). Les variables prédictives sont généralement représentées de manière plus compacte, sous la forme d'une image où la couleur de chaque pixel représente l'intensité du régresseur: c'est la **matrice du modèle** (*design matrix* en anglais). Le graphique est adapté d'un [code python](https://dartbrains.org/content/GLM.html) produit par l'équipe Dartbrains, ainsi que d'un [tutoriel nilearn](https://nilearn.github.io/glm/first_level_model.html) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```

D'un point de vue mathématique, le modèle de régression multiple, parfois appelé modèle linéaire général, consiste simplement à incorporer plus de variables dans la "loi" qui tente de prédire la variable dépendante à partir des régresseurs:
`densite_matiere_grise = b0 + b1 * age + b2 * sexe + e`

Le seul nouveau coefficient est `b2`, qui dans ce cas mesure la différence entre la moyenne de matière grise entre les femmes (codées avec un 0 dans le modèle) et les hommes (codés avec un 1 dans le modèle), **après un ajustement pour l'âge des sujets**. Ce type de codage est utilisé avec les données catégorielles et s'appelle une **variable indicatrice** (*dummy variable* en anglais). Il permet d'intégrer des tests de différence de moyenne entre les groupes dans un modèle de régression.

```{admonition} Régression multiple et statistiques classiques
:class: tip
:name: stats-regression
Le modèle de régression multiple est très flexible. Il est possible de formuler la plupart des tests statistiques classiques tels que l'analyse de variance (ANOVA) ou bien le test d'égalité des moyennes de Student (t-test) à l'aide du modèle de régression linéaire. Voir ce [guide](https://lindeloev.github.io/tests-as-linear/) pour plus de détails.
```

### Cartes statistiques
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]
second_level_model = SecondLevelModel(smoothing_fwhm=5.0, mask_img=brain_mask)
second_level_model = second_level_model.fit(gray_matter_map_filenames,
                                            design_matrix=design_matrix)
beta0 = second_level_model.compute_contrast(second_level_contrast="intercept", output_type="effect_size")
beta1 = second_level_model.compute_contrast(second_level_contrast="age", output_type="effect_size")
beta2 = second_level_model.compute_contrast(second_level_contrast="sexe", output_type="effect_size")

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 14))

ax = plt.subplot2grid((2, 4), (0, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    beta0, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, black_bg=False, display_mode='ortho', colorbar=True, title='intercept (b0)')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((2, 4), (0, 2), colspan=2)
roi_img = plotting.plot_stat_map(
    beta1, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, black_bg=False, display_mode='ortho', colorbar=True, title='effet de l\'âge (b1)')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((2, 4), (1, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    beta2, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, black_bg=False, display_mode='ortho', colorbar=True, title='effet du sexe (b2)')
roi_img.add_markers([coords[1]], colors[1], 100)

fig.savefig(
  "cartes_statistiques/multi-regression-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```
```{figure} cartes_statistiques/multi-regression-fig.png
---
name: multi-regression-fig
width: 800px
---
Cartes de paramètres statistiques dans une régression linéaire multiple massivement univariée. Haut gauche: intercept `b0`, haut droite: effet linéaire de l'âge `b1`, bas gauche: effet linéaire du sexe `b2`. Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_oasis.html#sphx-glr-auto-examples-05-glm-second-level-plot-oasis-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```

Une caractéristique qui peut être légèrement contre-intuitive avec la régression multiple est que la carte présentant l'effet de l'âge ici est différente de celle présentée dans la section portant sur la régression simple. En effet, l'effet de l'âge est maintenant évalué _après avoir pris en compte des différences de sexe_. Malgré cela, le résultat de la régression n'a pas changé de manière frappante. La densité de matière grise diminue avec l'âge dans la majeure partie de la matière grise (en bleu). Elle augmente avec l'âge (en rouge) à des endroits qui ne contiennent pas de matière grise: autour des ventricules et en périphérie du cerveau. Ces espaces sont remplis de liquide céphalo-rachidien, qui s'étend avec l'âge. À leur frontière, une partie des voxels est classée à tort comme de la matière grise, à cause de l'{ref}`effet de volume partiel <volume-partiel-tip>`, ce qui produit cette augmentation apparente. L'analyse sur la variable `sexe` montre que la densité de matière grise est plus élevée (en moyenne) chez les hommes dans une grande partie du cerveau, alors que la tendance est inversée au niveau du cervelet. Attention: la taille de la tête ne fait pas partie du modèle, et elle diffère en moyenne entre femmes et hommes. Une partie de cet effet pourrait donc simplement refléter cette différence.

## Tests statistiques

### Tests t et valeur p
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]

from nilearn.image import new_img_like, get_data
from scipy.stats import norm

def neg_log10_p_bilateral(z_img):
    """-log10(p) bilatéral: un effet négatif compte autant qu'un effet positif."""
    p_bilateral = 2 * norm.sf(np.abs(get_data(z_img)))
    return new_img_like(z_img, -np.log10(p_bilateral))

z_score = second_level_model.compute_contrast(second_level_contrast="age", output_type="z_score")
neg_log_pval = neg_log10_p_bilateral(z_score)
# Même échelle pour les données originales et permutées, pour pouvoir les comparer
vmax_log_p = float(get_data(neg_log_pval).max())
vmax_z = float(np.abs(get_data(z_score)).max())

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 6))

ax = plt.subplot2grid((1, 4), (0, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    axes=ax, black_bg=True, display_mode='ortho', colorbar=True, title='t-test (âge)')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((1, 4), (0, 2), colspan=2)
roi_img = plotting.plot_stat_map(
    neg_log_pval, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig,
    cmap='inferno', vmin=0, vmax=vmax_log_p,
    axes=ax, black_bg=True, display_mode='ortho', colorbar=True, title='significativité (-log10(p))')
roi_img.add_markers([coords[1]], colors[1], 100)

fig.savefig(
  "cartes_statistiques/tmap-pval-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```
```{figure} cartes_statistiques/tmap-pval-fig.png
---
name: tmap-pval-fig
width: 800px
---
Tests statistiques sur la significativité de l'association entre densité de matière grise et âge. Test t de Student (gauche) et significativité `-log10(p)` (droite). La valeur `p` est bilatérale: une diminution de la densité avec l'âge (en bleu à gauche) est aussi significative qu'une augmentation de même amplitude (en rouge). Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_second_level_one_sample_test.html#sphx-glr-auto-examples-05-glm-second-level-plot-second-level-one-sample-test-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
Une fois que l'on a estimé l'effet de certaines variables explicatives (par exemple, l'âge) sur notre variable dépendante (par exemple, la densité de matière grise), il est nécessaire de tester la **significativité** de cet effet. À cette fin, on utilise l'amplitude des résidus pour estimer la taille d'effet que l'on pourrait observer par chance, si uniquement ces résidus étaient présents. On en déduit un test `t` de Student, qui se comporte comme une [loi normale](https://fr.wikipedia.org/wiki/Loi_normale) quand le nombre de sujets est grand. Pour chaque voxel, on a donc une statistique `t` différente, et on peut calculer la probabilité `p` d'observer une statistique **au moins aussi extrême** (aussi éloignée de zéro, positive ou négative) sous l'**hypothèse nulle**, où l'effet de la variable explicative est exactement zéro.

### Hypothèse nulle
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]

# On permute l'âge entre les sujets: toute association réelle avec l'âge est détruite
rng = np.random.default_rng(1)
design_rand_matrix = design_matrix.copy()
design_rand_matrix["age"] = rng.permutation(design_matrix["age"].to_numpy())

second_level_model_rand = SecondLevelModel(smoothing_fwhm=5.0, mask_img=brain_mask)
second_level_model_rand = second_level_model_rand.fit(gray_matter_map_filenames,
                                                      design_matrix=design_rand_matrix)

z_score_rand = second_level_model_rand.compute_contrast(second_level_contrast="age", output_type="z_score")
neg_log_pval_rand = neg_log10_p_bilateral(z_score_rand)

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 6))

ax = plt.subplot2grid((1, 4), (0, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score_rand, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, vmax=vmax_z,
    axes=ax, black_bg=True, display_mode='ortho', colorbar=True, title='t-test (H0)')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((1, 4), (0, 2), colspan=2)
roi_img = plotting.plot_stat_map(
    neg_log_pval_rand, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    cmap='inferno', vmin=0, vmax=vmax_log_p,
    axes=ax, display_mode='ortho', colorbar=True, title='significativité H0 (-log10(p))')
roi_img.add_markers([coords[1]], colors[1], 100)

fig.savefig(
  "cartes_statistiques/null-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```
```{figure} cartes_statistiques/null-fig.png
---
name: null-fig
width: 800px
---
Tests statistiques sur la significativité de l'association entre densité de matière grise et âge, sous l'hypothèse nulle où il n'existe aucune association. Les données d'âge ont été permutées aléatoirement entre les sujets. Test t de Student (gauche) et significativité `-log10(p)` (droite). Les échelles de couleur sont les mêmes que dans la {numref}`tmap-pval-fig`, pour faciliter la comparaison. Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_second_level_one_sample_test.html#sphx-glr-auto-examples-05-glm-second-level-plot-second-level-one-sample-test-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```
Au coeur de l'interprétation de la valeur `p`, il y a ce qu'on appelle l'**hypothèse nulle**. Pour essayer de comprendre ce que cela veut dire, faisons une expérience. Nous allons recommencer toute la procédure d'estimation de l'effet de l'âge sur la densité de matière grise. Mais cette fois ci, au lieu d'utiliser l'âge réel des sujets, nous allons mélanger ces valeurs aléatoirement (on parle de [permutations](https://fr.wikipedia.org/wiki/Permutation)). La distribution des tests `t` et des valeurs `p` est présentée dans la {numref}`null-fig`. De manière frappante, les valeurs `t` sont beaucoup plus petites avec les valeurs d'âge aléatoires que lorsqu'on a fait l'analyse avec les vraies valeurs, mais certaines valeurs restent élevées. On a réalisé une expérience sous l'hypothèse nulle, où il n'existe aucune association avec l'âge. La valeur `p` nous indique la **fréquence** avec laquelle on trouverait, sous l'hypothèse nulle, un effet de l'âge au moins aussi extrême que celui observé dans l'échantillon original. Pour estimer cela directement, il faudrait recommencer l'expérience que l'on vient de faire avec des milliers de permutations! Mais il existe aussi des méthodes approximées plus rapides.

### Comparaisons multiples
```{code-cell} ipython 3
:tags: ["hide-input", "remove-output"]

from nilearn.glm import threshold_stats_img
# Seuils bilatéraux: |z| > 1,96 pour p<0,05, |z| > 3,29 pour p<0,001
p05_uncorrected = norm.isf(0.05 / 2)
p001_uncorrected = norm.isf(0.001 / 2)

# On génère la Figure
from nilearn import plotting
import seaborn as sns
fig = plt.figure(figsize=(24, 18))

ax = plt.subplot2grid((3, 4), (0, 2), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score, threshold=p05_uncorrected, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test, p<0,05')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((3, 4), (1, 2), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score, threshold=p001_uncorrected, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test, p<0,001')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((3, 4), (2, 2), colspan=2)
thresholded_map, threshold = threshold_stats_img(
    z_score, mask_img=brain_mask, alpha=.05, height_control='bonferroni', two_sided=True)
roi_img = plotting.plot_stat_map(
    z_score, threshold=threshold, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test, p<0,05 corrigé')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((3, 4), (0, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score_rand, threshold=p05_uncorrected, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test (H0), p<0,05')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((3, 4), (1, 0), colspan=2)
roi_img = plotting.plot_stat_map(
    z_score_rand, threshold=p001_uncorrected, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test (H0), p<0,001')
roi_img.add_markers([coords[1]], colors[1], 100)

ax = plt.subplot2grid((3, 4), (2, 0), colspan=2)
thresholded_map_rand, threshold_rand = threshold_stats_img(
    z_score_rand, mask_img=brain_mask, alpha=.05, height_control='bonferroni', two_sided=True)
roi_img = plotting.plot_stat_map(
    z_score_rand, threshold=threshold_rand, bg_img=gray_matter_map_filenames[0], cut_coords=coords[1], figure=fig, black_bg=True,
    axes=ax, display_mode='ortho', colorbar=True, title='t-test (H0), p<0,05 corrigé')
roi_img.add_markers([coords[1]], colors[1], 100)

fig.savefig(
  "cartes_statistiques/threshold-fig.png",
  dpi=300,
  bbox_inches="tight",
  pad_inches=0
)

```
```{figure} cartes_statistiques/threshold-fig.png
---
name: threshold-fig
width: 800px
---
Effet de différentes stratégies de seuillage sur l'association entre l'âge et la densité de matière grise. À gauche: données sous l'hypothèse nulle (valeurs d'âge permutées au travers des sujets). À droite: données originales. Ligne 1: seuil `p<0,05` non corrigé pour les comparaisons multiples (`|z|>1,96`); ligne 2: seuil `p<0,001` non corrigé pour les comparaisons multiples (`|z|>3,29`); ligne 3: seuil `p<0,05` corrigé pour les comparaisons multiples par l'approche de Bonferroni (`|z|>5,19`). Tous les seuils sont bilatéraux. Cette figure est adaptée d'un tutoriel de la librairie [nilearn](https://nilearn.github.io/auto_examples/05_glm_second_level/plot_thresholding.html#sphx-glr-auto-examples-05-glm-second-level-plot-thresholding-py) (cliquer sur + pour voir le code). Cette figure est distribuée sous licence [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
```

Maintenant que l'on a discuté de l'interprétation de la valeur `p`, on doit maintenant décider d'un seuil à appliquer sur les valeurs `p`. Si l'on utilise le seuil habituel `p<0,05`, cela signifie que pour 20 permutations, on détectera une association 1 fois (en moyenne) pour un voxel donné. Mais comme on a des centaines de milliers de voxels dans le cerveau, cela veut dire que l'on va détecter 5% du cerveau (en moyenne sur un grand nombre de permutations)! Dans la permutation présentée en haut à gauche de la {numref}`threshold-fig`, environ 2% des voxels passent le seuil. Cette proportion varie beaucoup d'une permutation à l'autre: comme les voxels voisins sont corrélés, ils dépassent le seuil ensemble, par petites régions, plutôt qu'un par un. Il s'agit du **problème de comparaisons multiples**, et plus on fait de tests, plus ce problème est important.

Si l'on abaisse le seuil à `p<0,001`, on ne détecte plus que 0,1% du cerveau (en moyenne) sous l'hypothèse nulle, et on observe en effet qu'il ne reste presque plus de voxels dans la figure de gauche, 2e ligne de la {numref}`threshold-fig`.

La méthode la plus simple pour corriger du problème de comparaisons multiples est d'utiliser un seuil corrigé `p<0,05/N`, où N est le nombre de comparaisons (c'est-à-dire de tests). Dans notre cas, on teste environ 235 000 voxels, donc on va utiliser `p<0,05/235 000`, soit environ `p<0,0000002`! Avec cette stratégie, aucun voxel ne passe le seuil dans notre expérience sous l'hypothèse nulle, voir figure en bas à gauche de la {numref}`threshold-fig`. En général, c'est ce qui se passe pour au moins 19 permutations sur 20.

L'approche de Bonferroni est toutefois **conservatrice**: elle traite les 235 000 tests comme s'ils étaient indépendants, alors que les voxels voisins sont corrélés. Le nombre de tests réellement indépendants est plus petit, et le seuil de Bonferroni est donc plus sévère que nécessaire. D'autres méthodes de correction sont couramment utilisées, par exemple le contrôle du taux de fausses découvertes (FDR, *false discovery rate*), les corrections au niveau des agrégats de voxels (*clusters*), ou bien des seuils estimés directement à l'aide de permutations, comme dans l'expérience ci-dessus.

Si l'on observe maintenant l'effet de ces différentes stratégies sur les données originales, on observe que plus le seuil `p` est petit, moins on détecte d'effets significatifs. Malgré tout, même avec `p<0,05` corrigé par l'approche de Bonferroni, on détecte toujours les effets principaux de l'âge.

```{admonition} Compromis résolution / puissance
:class: tip
:name: resolution-power
En règle générale, on doit faire un compromis entre la résolution (notre capacité à détecter des effets dans de petites régions du cerveau) et la puissance statistique (notre capacité à détecter des effets de petite taille). Si l'on veut une excellente résolution, on fait des tests à tous les voxels, mais on doit corriger pour un très grand nombre de comparaisons multiples. En revanche, si l'on ne teste qu'une valeur moyenne sur une région, on n'a qu'un seul test et aucune correction à appliquer, mais on ne sait pas ce qui se passe dans le reste du cerveau, ou à l'intérieur de cette région.
```
## Conclusion

* Le modèle de régression simple permet de prédire les observations d'une variable dépendante à partir d'une variable explicative.
* Ce modèle est appliqué indépendamment à chaque voxel (approche massivement univariée).
* Il est possible d'utiliser le modèle linéaire général pour tester simultanément l'effet de plusieurs variables explicatives sur la variable dépendante.
* Quand on effectue un grand nombre de tests statistiques à chaque voxel, il faut modifier le seuil de significativité du test (problème de comparaisons multiples).

## Exercices

Les exercices marqués d'un astérisque (*) sont plus difficiles.

```{admonition} Exercice 1
:class: note
Vrai/faux. Dans une analyse massivement univariée de cartes de densité de matière grise (VBM)…
 1. On estime un modèle de régression séparé pour chaque voxel.
 2. Les résultats obtenus à deux voxels voisins sont statistiquement indépendants.
 3. Le même modèle pourrait être appliqué à des cartes de métabolisme du glucose (FDG-TEP) recueillies chez plusieurs participants.
 4. Le même modèle pourrait être appliqué à des mesures prises sur des canaux en imagerie optique, ou à des mesures moyennes sur un faisceau de fibres en IRM de diffusion.
 5. On parle d'analyse multivariée, parce que l'on analyse un très grand nombre de voxels.
```

```{admonition} Exercice 2
:class: note
Vrai/faux. La situation suivante inclut un problème de comparaisons multiples:
 1. On mesure le volume cérébral chez 100 participants jeunes et 100 participants âgés, puis on compare statistiquement la moyenne des deux groupes.
 2. On répète un test statistique à chaque voxel d'une image du cerveau.
 3. On acquiert 300 volumes cérébraux chez un individu en IRMf.
 4. On a trois sous-groupes, et on compare statistiquement chacune des trois paires possibles de sous-groupes.
 5. On compare l'épaisseur corticale de deux groupes dans chacune des 68 régions d'un atlas.
```

```{admonition} Exercice 3
:class: note
Choisissez la bonne réponse. On observe une différence de moyenne entre deux groupes, et l'on effectue un test statistique qui nous donne une valeur `p`.
 1. La valeur `p` est la probabilité que l'hypothèse nulle (aucune vraie différence) soit vraie.
 2. Une faible valeur `p` indique une forte probabilité qu'il existe une vraie différence.
 3. La valeur `p` est la probabilité d'observer une différence au moins aussi grande que celle observée, s'il n'existait aucune vraie différence entre les deux groupes.
 4. La valeur `p` est la probabilité de se tromper en concluant qu'il existe une différence.
```

```{admonition} Exercice 4
:class: note
On considère les analyses suivantes:
 * (hippocampe) On compare le volume de l'hippocampe entre deux groupes de participants.
 * (VBM) On compare la densité de matière grise entre deux groupes de participants, à chaque voxel du cerveau.
 * (atlas) On compare le volume de régions cérébrales entre deux groupes de participants, à partir d'un atlas qui comprend 90 régions.
 * (FDG) On compare le métabolisme du glucose entre deux groupes de participants à chaque voxel du cerveau, à l'aide de la FDG-TEP.

On classe les analyses en fonction du nombre de comparaisons multiples impliquées. Choisissez la bonne réponse:
 1. VBM > atlas
 2. atlas > hippocampe
 3. atlas > FDG
 4. Réponses 1 et 2.
 5. Réponses 1, 2 et 3.
```

```{admonition} Exercice 5
:class: note
On souhaite comparer la connectivité au repos en IRMf entre deux groupes de participants, jeunes et âgés, à partir d'une région cible dans le cortex cingulaire postérieur (une région du réseau du mode par défaut). On applique un modèle linéaire général à chaque voxel.
 1. Décrivez les variables prédictives indispensables à inclure dans ce modèle.
 2. Quelles autres variables vous semble-t-il important d'inclure dans le modèle?
 3. L'ajout de ces variables peut-il modifier la différence estimée entre personnes jeunes et âgées?
```

```{admonition} Exercice 6
:class: note
Pour répondre aux questions de cet exercice, lisez d'abord l'article *Tau pathology in cognitively normal older adults* de Ziontz et collaborateurs (disponible comme [prépublication](https://hdl.handle.net/10.1101%2F611186) sur bioRxiv sous licence CC0). Les questions suivantes portent sur l'analyse voxel par voxel de l'article, et requièrent des réponses à développement court.
- Quelle est la variable dépendante du modèle linéaire?
- Quelles variables explicatives sont incluses dans le modèle linéaire?
- Sait-on combien de comparaisons multiples sont faites?
- Comment le problème des comparaisons multiples est-il traité? Est-ce une correction au sens où l'entend ce chapitre?
```

```{admonition} Exercice 7
:class: note
Dans une analyse VBM, on estime le modèle `densite = b0 + b1 * age + e` chez des adultes de 18 à 90 ans. Pour un voxel, on obtient `b0 = 0,60` et `b1 = -0,003` (l'âge est en années).
 1. Quelle densité de matière grise le modèle prédit-il pour une personne de 30 ans? De 70 ans?
 2. Une participante de 70 ans a une densité mesurée de `0,45` à ce voxel. Que vaut son résidu?
 3. Peut-on dire que la densité de matière grise à la naissance est de `0,60` à ce voxel? Justifiez.
```

```{admonition} Exercice 8
:class: note
On estime à chaque voxel le modèle `densite = b0 + b1 * age + b2 * sexe + e`, où la variable indicatrice `sexe` vaut 0 pour les femmes et 1 pour les hommes. À un voxel, on obtient `b2 = 0,02`.
 1. Interprétez la valeur de `b2` en une phrase.
 2. Une collègue refait l'analyse en codant plutôt les femmes par 1 et les hommes par 0. Quelle valeur de `b2` obtient-elle? Le coefficient de l'âge `b1` change-t-il?
```

```{admonition} Exercice 9*
:class: note
Deux équipes analysent les mêmes 100 cartes VBM, avec le même masque du cerveau de 235 000 voxels et le même modèle. La seule différence est le lissage spatial: l'équipe A lisse les cartes avec un noyau de 5 mm, l'équipe B avec un noyau de 12 mm. Les deux équipes appliquent une correction de Bonferroni pour `p<0,05`.
 1. Le seuil corrigé de Bonferroni est-il le même pour les deux équipes? Justifiez.
 2. Pour laquelle des deux équipes la correction de Bonferroni est-elle la plus conservatrice, c'est-à-dire la plus sévère par rapport à ce qui serait nécessaire? Justifiez.
```

```{admonition} Exercice 10
:class: note
Une équipe s'attend à ce qu'une maladie réduise légèrement la densité de matière grise dans l'ensemble de l'hippocampe. Elle hésite entre deux analyses chez les mêmes participants:
 * (A) une analyse VBM à chaque voxel du cerveau, avec une correction de Bonferroni;
 * (B) un seul test, sur la densité moyenne de matière grise dans l'hippocampe.
 1. Quelle analyse a le plus de chances de détecter cet effet? Justifiez.
 2. Qu'est-ce que l'analyse (B) ne permet pas de savoir?
```

## Contributeurs

🤔 Contenu | 💻 Code | 🧩 Quizz | 👀 révision du texte
::::{grid}
:::{grid-item}
![Lune Bellec](https://avatars.githubusercontent.com/u/1670887?v=4?s=100)
[Lune bellec](https://github.com/lunebellec) 🤔💻🧩👀
:::

:::{grid-item}
![Eddy Fortier](https://avatars.githubusercontent.com/u/72314243?v=4?s=100)
[Eddy Fortier](https://github.com/e-fortier)
👀
:::
:::{grid-item}
![Élisabeth Loranger](https://avatars.githubusercontent.com/u/90270981?v=4?s=100)
[Élisabeth Loranger](https://github.com/elisabethloranger)
🤔
:::

::::
