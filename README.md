# WLOC 虚拟定位控制页

这是一个部署在 **Cloudflare Workers / Pages** 上的个人工具，用于配合 iOS 的 WLOC 定位模块管理测试坐标。

它可以接收地图分享链接或经纬度，解析出坐标，并在中国大陆场景下将 **GCJ-02** 转换为 **WGS84**，再通过 WLOC 模块写入设备。

## 主要功能

- 提供手机端可用的虚拟定位控制网页；
- 输入 Apple Maps、Google Maps、高德、百度地图链接或经纬度；
- 服务端解析 Apple Maps、高德短链及坐标文本；
- 自动执行 GCJ-02 → WGS84 坐标转换；
- 保存常用地点并查看当前生效坐标；
- 提供 `/api/parse` 接口，方便快捷指令或其他工具调用；
- 支持部署到 Cloudflare Workers 或 Cloudflare Pages。

## 使用前提

这个网页本身不会直接改变设备定位。实际使用还需要：

1. iOS 设备已安装并启用 WLOC 定位模块；
2. 代理工具已启用 HTTPS 解密 / MITM；
3. MITM 主机名包含 `gs-loc.apple.com`；
4. 设备已正确安装并信任相关证书和重写规则。

## 项目结构

- `src/index.js`：Cloudflare Worker 入口和坐标解析 API；
- `src/parse.js`：地图链接解析及坐标系转换；
- `src/page.js`：网页控制界面；
- `wloc-worker.js`：单文件 Worker 版本；
- `functions/`：Cloudflare Pages Functions 入口。

## 说明

这是个人设备测试和定位调试工具。请仅用于自己有权控制的设备和合法测试场景，不要用于伪造身份、地区资格或规避平台规则。
