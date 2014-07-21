In Wakari, click the **Terminals** tab, then select `Shell` and `np18py27-1.9`
(or some other environment you have created) and then click + Tab:

Then clone the secoora repo:

`git clone https://github.com/ioos/secoora.git`

and add the requirements directly to your conda environment from @rsignell-usgs binstar channel:

```bash
conda config --add channels https://conda.binstar.org/rsignell
conda install iris pyoos folium vincent
```

then navigate to the secoora repo using the file browser on the left, and run the notebook called `inundation_secoora.ipynb`.

Don't forget to click the little security shield in the Chrome navigation bar that says "allow unsafe scripts" so that the javascript plots can work!