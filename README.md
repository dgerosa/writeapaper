# writeapaper

This is a template repository to write scientific papers with latex and git. 

A github action will compile the paper at every commit. The latest version is made available at this permanent URL

> [github.com/dgerosa/writeapaper/blob/build/draft.pdf](https://github.com/dgerosa/writeapaper/blob/build/draft.pdf)


#### Instructions

- Click on "use this template", top right corner. Create your repository.
- Remove the placeholders in the `draft` directory.
- Pick your journal from the `template` directory and copy its content into `draft`.

There are two variables in `.github/workflows/writeapaper.yml` that you might want to change, which set the directory (`DIR`) and the filename (`FILE`) of the tex file you want to compile.

If you need some common journal abbreviations, you can copy `more/journals.sty` in your working directory. But don't do it, [filltex](https://github.com/dgerosa/filltex) is better.


#### Available templates
The `template` directories contains tex classes for some of the journals I commonly use:

- **A&A**: Astronomy & Astrophysics
- **APJ**: Astrophysical Journal
- **CQG**: Classical and Quantum Gravity
- **MNRAS**: Monthly Notices of the Royal Astronomical Society
- **OJA**: Open Journal of Astrophysics
- **PRD**: Physical Review D
- **PRL**: Physical Review Letters
