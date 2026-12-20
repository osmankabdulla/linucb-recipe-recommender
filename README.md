# Contextual Bandits for Recipe Recommendations

Tag features, linear preferences and online LinUCB exploration.

## Approach
- Built recipe-tag matrices and preference ratings.
- Fit ridge model and confidence bounds.
- Implemented online LinUCB updates and tracked recommendations.

## Recorded results
- Recorded run produced 100 recommendations covering 95 unique recipes.

## Limitations
Single educational preference simulation; coverage is not ranking quality or production validation.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [linucb_recommender.ipynb](linucb_recommender.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Supply recipes.tsv, recipe-tags.tsv and ratings.tsv locally from DX704 project 4.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-04
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
