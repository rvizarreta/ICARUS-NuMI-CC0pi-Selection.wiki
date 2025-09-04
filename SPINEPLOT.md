## The ```.toml``` File

You will make your analysis notebooks on the a directory located in the ```/spineplot``` directory. Here is an example below of a configuration file that is used to make analyses.

```bash
[[this_includes]]
file = '../configurations/common/variables.toml'

[[this_includes]]
file = '../configurations/common/styles.toml'

[samples]
[samples.mc]
key = "nominal"
exposure_type = "pot"
trees = ['selected']

[output]
path = '.'

[analysis]
ordinate_sample = 'mc'
category_branch = 'true_category'
category_assignment = [[0], [1], [2], [3], [4], [5], [6]]
category_labels = ['1$\\mu$1pi', '1$\\mu$Npi', '1$\\mu$0pi', 'Other CC','NC','Out of FV','Cosmic']
category_colors = ['C0', 'C1', 'C3','C4', 'C5', 'C6', 'C7']
category_types = ['histogram', 'histogram', 'histogram','histogram','histogram','histogram','histogram']

[[figure]]
name = 'true_category'
type = 'SimpleFigure'
style = 'selected_icarus'
[[figure.artists]]
type = 'SpineSpectra1D'
variable = 'true_category'
draw_kwargs = {'show_component_number' = true, 'show_component_percentage' = true, 'invert_stack_order' = false}
```

Let's go item by item:

* **File Includes:** The ```[[this_includes]]``` sections work like importing libraries in code - they pull in common configurations for variables and plotting styles, promoting reusability across different analyses.
- ```/configuration/common/styles.toml```: Style your figure. If it's the first time using this, you will need to change the ```style_sheet``` path to refer to the ```styles/muon2024.mplstyle``` (or any newer style.)
- ```/configuration/common/variables.toml```: Here you set different styles you can set for your plots.

* **Samples Configuration:** The ```[[samples.mc]]``` section defines your Monte Carlo dataset. The "nominal" key suggests this is your baseline simulation (as opposed to systematic variations), with exposure measured in "pot" (protons-on-target - the standard beam intensity measure in accelerator neutrino experiments). The ```trees = ['selected']``` indicates you're working with pre-filtered event data.

* **Analysis Setup:** This is where the physics classification happens. The ```category_branch = 'true_category'``` tells the system to use Monte Carlo truth information for event classification. The seven categories represent different neutrino interaction types.  $${\color{red}Note:\ The\ categories\ are\ defined\ on\ the\ .toml\ file\ for\ your\ analysis\ that\ you\ first\ generated}$$.   

* **Visualization:** The figure configuration creates a stacked histogram showing the distribution of these event categories. The SpineSpectra1D artist type generates a publication-quality plot with component numbers and percentages displayed.

<img width="637" height="475" alt="image" src="https://github.com/user-attachments/assets/fb19f741-9751-40ef-b955-8d638843bee9" />
