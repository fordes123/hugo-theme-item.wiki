
## 安装

1. 克隆本仓库

   ```shell
   git clone https://github.com/fordes123/hugo-theme-item
   cd hugo-theme-item
   ```

   > 亦可通过 Releases 下载 Source code 并解压至指定文件夹
2. 初始化

   ```shell
   npm install
   npm run init
   ```

3. 创建站点

   ```shell
   hugo new site <site-name>
   ```

   > 请将 `<site-name>` 替换为站点名称
4. 修改配置

   ```shell
   cd <site-name>
   echo "theme = 'hugo-theme-item'" >> hugo.toml
   ```

5. 预览

   ```shell
   npm run dev -- -s <site-name>
   ```