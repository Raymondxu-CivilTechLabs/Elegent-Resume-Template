# Elegant Resume Template

English version | [中文说明](README_CN.md)

An open-source LaTeX resume template for bilingual CVs, academic profiles, and polished PDF resumes.

This repository provides a clean, formal layout that works well for job applications, personal websites, and academic or research profiles. It includes both Chinese and English source files, so you can maintain one structure and switch languages without rebuilding the template.

## Intended use

- Job applications for universities, companies, research institutes, and engineering firms.
- A downloadable PDF resume linked from a personal website or portfolio.
- Academic profiles for master's students, Ph.D. candidates, researchers, and faculty applicants.

## Repository contents

- `cv_cn.tex`: Main Chinese resume source file.
- `cv_en.tex`: Main English resume source file, adjusted to match common Western resume conventions.
- `resume.cls`: Custom LaTeX class that controls the layout, headers, and section styling.
- `profile.jpg`: Profile photo shown in the header.
- `fonts/`: Font resources required by the template.

## Getting started

1. Open `cv_cn.tex` if you want the Chinese version, or `cv_en.tex` if you want the English version.
2. Replace `profile.jpg` with your own photo if needed, while keeping the same file name.
3. Edit the content directly in the `.tex` file you are using.
4. Compile with XeLaTeX. A typical command is:

```bash
latexmk -xelatex cv_cn.tex
```

If you are building the English version, replace `cv_cn.tex` with `cv_en.tex`.

## Build notes

- XeLaTeX is recommended.
- If compilation fails because of fonts, confirm that everything inside `fonts/` is still present.
- If the content runs too long, reduce the number of bullets in each section or trim less important items.

## Customization tips

- Keep `resume.cls` unchanged unless you want to change the overall layout.
- Most personal edits should happen in `cv_cn.tex` or `cv_en.tex`.
- If you want a different photo or different fonts, update the corresponding file references in the source.

## Support

If this template helps you, feel free to star the repository, open an issue, or submit a pull request.

| Action | Link |
| --- | --- |
| Star | [GitHub repository](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template) |
| Issue | [Issue tracker](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/issues) |
| Pull request | [Pull requests](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/pulls) |
| Sponsor | [GitHub Sponsors](https://github.com/sponsors/Raymondxu-CivilTechLabs) |

## Credits

- Author: RaymondXu
- GitHub: [https://github.com/Raymondxu-CivilTechLabs](https://github.com/Raymondxu-CivilTechLabs)
- Website: [https://raymondxu.top](https://raymondxu.top)
- Last updated: 2026

This repository keeps only the template and example content. All original personal information has been removed.
