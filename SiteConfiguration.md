## 站点配置

配置文件位于 `<site-name>/hugo.yaml` (以 `yaml` 格式为例)

```yaml
params:

  # 站点图标，应为 `<site-name>/static/` 目录的相对路径
  favicon: "favicon.ico"

  # 默认主题模式，可选 dark light default
  themePreset: default

  # 站点基本信息
  siteName: "ITEM"
  siteDesc: "Just so so"
  author: "fordes123"

  # 一言
  # 参考文档: https://developer.hitokoto.cn/sentence/
  hitokoto:
    enable: true
    category:
      - "i"
      - "k"

  # 侧栏 自定义项
  sidebar:
    - name: 示例
      # icon 请参阅下文: 图标配置
      icon: lucide-book
      url: "https://item-hugo.fordes.dev/"

    - name: Github
      icon: lucide-github
      url: "https://github.com/fordes123/hugo-theme-item"

  # 页脚 自定义项
  footer:
    - name: Github
      url: "https://github.com/fordes123/hugo-theme-item"
```