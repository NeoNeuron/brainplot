# Macaque Brain M132 Parcellation Visualization

High-quality visualization of the M132 (Markov et al., 2012) macaque brain parcellation using the Yerkes19 surface atlas. This notebook renders all 93 cortical areas with their original atlas colors.

## Dataset

- **Template**: Yerkes19 Surface Atlas v1.2 (32k fs_LR resolution)
- **Surfaces**: Inflated left/right hemisphere meshes
- **Parcellation**: M132 atlas with 93 distinct cortical areas
- **Format**: CIFTI dense label file (.dlabel.nii)

## Installation

```bash
pip install -r requirements.txt
```

Or install individually:

```bash
pip install surfplot brainspace nibabel numpy matplotlib
```

## Usage

Run the Jupyter notebook:

```bash
jupyter notebook macaque_brain_visualization.ipynb
```

The notebook automatically:
1. Loads Yerkes19 inflated surfaces from `data/`
2. Extracts the M132 parcellation from the CIFTI file
3. Maps grayordinates to surface vertices (L/R hemispheres)
4. Visualizes all 93 areas with original M132 colors
5. Displays a complete reference legend with area names

## Output

- **Lateral view**: Standard horizontal brain view
- **Medial view**: Inner surface of each hemisphere  
- **Legend**: All 93 areas with color patches and labels

## File Formats

- **`.surf.gii`** (GIFTI) - Surface geometry with vertices and triangular faces
- **`.dlabel.nii`** (CIFTI Dense Label) - Multi-map parcellation data with embedded label tables

## Data Sources

- **Yerkes19 Atlas**: https://balsa.wustl.edu/study/show/9Zkk
- **M132 Atlas**: Markov et al., 2012 "A Weighted and Directed Interareal Connectivity Matrix for Macaque Cerebral Cortex", Cerebral Cortex

## Citation

If you use this code or visualization, please cite:

```
Markov, N. T., et al. (2012). A weighted and directed interareal connectivity 
matrix for macaque cerebral cortex. Cerebral Cortex, 24(2), 3527-3548.

Seidlitz, J., et al. (2018). A population MRI brain template and analysis tools 
for the Macaque. NeuroImage, 171, 438-447.
```

### Visualization Issues
```python
# Check surface structure
import nibabel as nib
surf = nib.load('surface.gii')
print(f"Arrays: {len(surf.darrays)}")
print(f"Vertices shape: {surf.darrays[0].data.shape}")
print(f"Faces shape: {surf.darrays[1].data.shape}")
```

## Additional Resources

- [surfplot documentation](https://surfplot.readthedocs.io/)
- [brainspace documentation](https://brainspace.readthedocs.io/)
- [neuromaps documentation](https://netneurolab.github.io/neuromaps/)
- [nibabel documentation](https://nipy.org/nibabel/)

## License

This demo code is provided as-is for educational purposes.
