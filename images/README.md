# 静态卡片图备份

部署 Pages 仓时，把当前整图卡片二维码放到这里，文件名固定 `qr-card.png`，供 `static.html` 纯静态壳使用。

业务媒体图不进 git（R-06），从媒体仓/线上取图后随 Pages 仓推。回源壳 `index.html` 的图走主站 `fh/qr_pub.php`，不依赖本目录。
