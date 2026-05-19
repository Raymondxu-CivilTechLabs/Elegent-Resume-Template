# Elegant Resume Template

[中文说明](#cn) | [English README](#en)

An open-source LaTeX resume template for bilingual CVs, academic profiles, and polished PDF resumes.

This repository provides a clean, formal layout that works well for job applications, personal websites, and academic or research profiles. It includes both Chinese and English source files, so you can maintain one structure and switch languages without rebuilding the template.

<a id="cn"></a>
## 中文说明

这是一个用于中英文简历和学术主页 PDF 输出的 LaTeX 简历模板。

仓库提供中英文两个版本的源文件，适合求职投递、个人主页附件、学术介绍页等场景。你可以直接编辑对应的 `.tex` 文件，并使用 XeLaTeX 生成排版统一、风格正式的 PDF 简历。

### 适用场景

- 求职简历：投递高校、企业、研究院、设计院等岗位。
- 个人主页：作为网页下载版 PDF 简历附件。
- 学术介绍：研究生、博士生、科研人员的个人简介与成果展示。

### 仓库文件

- `cv_cn.tex`：中文简历主文件，所有内容都从这里修改。
- `cv_en.tex`：英文简历主文件，内容和结构面向欧美简历习惯。
- `resume.cls`：简历样式类文件，控制版式、页眉和标题风格。
- `profile.jpg`：头像文件，页眉右上角显示。
- `fonts/`：字体资源目录，模板依赖其中的中文与英文字体文件。

### 使用方法

1. 中文版直接编辑 `cv_cn.tex`，英文版直接编辑 `cv_en.tex`。
2. 将 `profile.jpg` 替换成你自己的照片，文件名保持一致即可。
3. 如果要替换字体，修改 `.tex` 文件里 `fonts/` 相关的字体路径配置。
4. 推荐使用 `latexmk -xelatex cv_cn.tex` 编译，也可以在 VS Code 里使用 XeLaTeX 直接构建。

如果你要生成英文版 PDF，把第 4 步里的文件名改成 `cv_en.tex` 即可。

### 编译建议

- 运行环境建议使用 XeLaTeX。
- 如果编译报字体错误，先确认 `fonts/` 目录下的字体文件是否完整。
- 如果页面内容过长，可以适当删减条目或调整每个 section 的项目数量。

### 项目支持

如果这个模板对你有帮助，欢迎给仓库点一个 Star，或者提交 Issue / Pull Request。

| 项目 | 链接 |
| --- | --- |
| Star | [GitHub 仓库](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template) |
| Issue | [Issue 页面](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/issues) |
| Pull Request | [Pull Request 页面](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/pulls) |
| Sponsor | [GitHub Sponsors](https://github.com/sponsors/Raymondxu-CivilTechLabs) |

### 版权信息

- 制作者：RaymondXu
- GitHub：[https://github.com/Raymondxu-CivilTechLabs](https://github.com/Raymondxu-CivilTechLabs)
- 网站：[https://raymondxu.top](https://raymondxu.top)
- 更新时间：2026

本仓库仅保留模板和示例内容，原始个人信息已移除。

<a id="en"></a>
## English README

An open-source LaTeX resume template for bilingual CVs, academic profiles, and polished PDF resumes.

This repository provides a clean, formal layout that works well for job applications, personal websites, and academic or research profiles. It includes both Chinese and English source files, so you can maintain one structure and switch languages without rebuilding the template.

### Intended use

- Job applications for universities, companies, research institutes, and engineering firms.
- A downloadable PDF resume linked from a personal website or portfolio.
- Academic profiles for master's students, Ph.D. candidates, researchers, and faculty applicants.

### Repository contents

- `cv_cn.tex`: Main Chinese resume source file.
- `cv_en.tex`: Main English resume source file, adjusted to match common Western resume conventions.
- `resume.cls`: Custom LaTeX class that controls the layout, headers, and section styling.
- `profile.jpg`: Profile photo shown in the header.
- `fonts/`: Font resources required by the template.

### Getting started

1. Open `cv_cn.tex` if you want the Chinese version, or `cv_en.tex` if you want the English version.
2. Replace `profile.jpg` with your own photo if needed, while keeping the same file name.
3. Edit the content directly in the `.tex` file you are using.
4. Compile with XeLaTeX. A typical command is:

```bash
latexmk -xelatex cv_cn.tex
```

If you are building the English version, replace `cv_cn.tex` with `cv_en.tex`.

### Build notes

- XeLaTeX is recommended.
- If compilation fails because of fonts, confirm that everything inside `fonts/` is still present.
- If the content runs too long, reduce the number of bullets in each section or trim less important items.

### Customization tips

- Keep `resume.cls` unchanged unless you want to change the overall layout.
- Most personal edits should happen in `cv_cn.tex` or `cv_en.tex`.
- If you want a different photo or different fonts, update the corresponding file references in the source.

### Support

If this template helps you, feel free to star the repository, open an issue, or submit a pull request.

| Action | Link |
| --- | --- |
| Star | [GitHub repository](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template) |
| Issue | [Issue tracker](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/issues) |
| Pull request | [Pull requests](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/pulls) |
| Sponsor | [GitHub Sponsors](https://github.com/sponsors/Raymondxu-CivilTechLabs) |

### Credits

- Author: RaymondXu
- GitHub: [https://github.com/Raymondxu-CivilTechLabs](https://github.com/Raymondxu-CivilTechLabs)
- Website: [https://raymondxu.top](https://raymondxu.top)
- Last updated: 2026

This repository keeps only the template and example content. All original personal information has been removed.
