# Elegant-resume

这是一个中文简历模板，适合用于求职简历、个人主页下载版简历，以及研究生和科研人员的个人介绍页。

模板采用 LaTeX 编写，排版风格偏正式，适合直接生成 PDF 简历，也可以作为你自己的开源简历仓库骨架使用。

## 适用场景

- 求职简历：投递高校、企业、研究院、设计院等岗位。
- 个人主页：作为网页下载版 PDF 简历附件。
- 学术介绍：研究生、博士生、科研人员的个人简介与成果展示。

## 文件说明

- `cv_cn.tex`：中文简历主文件，所有内容都从这里修改。
- `cv_en.tex`：英文简历主文件，内容和结构面向欧美简历习惯。
- `resume.cls`：简历样式类文件，控制版式、页眉和标题风格。
- `profile.jpg`：头像文件，页眉右上角显示。
- `fonts/`：字体资源目录，当前模板依赖其中的中文与英文字体文件。

## 如何使用

1. 中文版直接编辑 `cv_cn.tex`，英文版直接编辑 `cv_en.tex`。
2. 将 `profile.jpg` 替换成你自己的照片，文件名保持一致即可。
3. 如果要替换字体，修改 `cv_cn.tex` 里 `fonts/` 相关的字体路径配置。
4. 推荐使用 `latexmk -xelatex cv_cn.tex` 编译，也可以在 VS Code 里使用 XeLaTeX 直接构建。

如果你想生成英文版 PDF，把第 4 步里的文件名改成 `cv_en.tex` 即可。

## 编译建议

- 运行环境建议使用 XeLaTeX。
- 如果编译报字体错误，先确认 `fonts/` 目录下的字体文件是否完整。
- 如果页面内容过长，可以适当删减条目或调整每个 section 的项目数量。

## 项目支持

如果这个模板对你有帮助，欢迎给仓库点一个 Star，或者提交 Issue / Pull Request。

| 项目 | 链接 |
| --- | --- |
| Star | [https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template) |
| Issue | [https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/issues](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/issues) |
| Pull Request | [https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/pulls](https://github.com/Raymondxu-CivilTechLabs/Elegent-Resume-Template/pulls) |
| Sponsor | [https://github.com/sponsors/Raymondxu-CivilTechLabs](https://github.com/sponsors/Raymondxu-CivilTechLabs) |

## 版权信息

- 制作者：RaymondXu
- GitHub：[https://github.com/Raymondxu-CivilTechLabs](https://github.com/Raymondxu-CivilTechLabs)
- 网站：[https://raymondxu.top](https://raymondxu.top)
- 更新时间：2026

本仓库仅保留模板和示例内容，原始个人信息已移除。
