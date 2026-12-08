---
title: Courses
summary: My courses
type: landing

cascade:
  - target:
      path: '{/courses/*,/courses/*/**}'
    type: docs
    layout: course
    params:
      show_breadcrumb: true
sections:
  - block: markdown
    content:
      text: |
        # Courses

        非参数统计

        {{< cards >}}
          {{< card url="/courses/non-parametric/" title="非参数统计" icon="academic-cap" subtitle="非参数统计交互演示：正态计分、符号检验、KS 检验与相关系数。" >}}
        {{< /cards >}}
    design:
      css_class: course-index-section
---
