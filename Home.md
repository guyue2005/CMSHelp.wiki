# Cloud Media Sync 帮助说明
## 简介
cloud-media-sync（cms）--- 云端媒体库同步工具

监控115文件夹，生成emby可以识别的strm文件，支持增量，支持emby302。

本项目基于 [python-115⁠](https://github.com/ChenyangGao/web-mount-packs)，懂代码的可以看看，非常强大。

致谢：尽贫·禁评DDSRem

[TG反馈群⁠](https://t.me/+v08KwCO7jH0xNjZl)

## 主要功能

全量同步

增量同步（全自动，依赖115生活事件，也就是说你必须打开最近记录）

监控上传（只上传emby生成的标准格式的媒体图片）

自动整理（依赖[MoviePilot⁠](https://github.com/jxxghp/MoviePilot)进行媒体识别，只进行媒体整理和重命名，不会刮削图片和nfo，这个交给emby就行了）

emby302（集成的[emby2Alist⁠](https://github.com/bpking1/embyExternalUrl/tree/main/emby2Alist)）

企业微信菜单交互

115扫码登录

特点：生成拥有最快起播速度的strm直连；增量同步采用115生活事件，只需要请求一次接口就能知晓所有变动；自动整理会使用115的接口进行批量的重命名和移动；故已经最大程度的减少了对115接口的请求次数，减小风控几率。

使用增量同步前，必须执行完成一次全量同步

注：cms地址： [http://127.0.0.1:9527⁠](http://127.0.0.1:9527/) 、emby302地址为： [http://127.0.0.1:9096⁠](http://127.0.0.1:9096/)

注：如果你发现无法增量同步，请先看一下115生活事件里是否有记录，没有就不会同步。

## 安装步骤
1.创建cms文件夹

2.cms文件夹下创建cms.yml文件，内容如下

```yaml
version: '3.5'
services:
  cloud-media-sync:
    privileged: true
    container_name: cloud-media-sync
    image: imaliang/cloud-media-sync:latest
    restart: always
    volumes:
      - './config:/config'
      - './logs:/logs'
      - './cache:/var/cache/nginx/emby'
      - '/data/media:/media'
    ports:
      - '9527:9527'
      - '9096:9096'
    environment:
      - PUID=0
      - PGID=0
      - UMASK=022
      - TZ=Asia/Shanghai
      - RUN_ENV=online
      - ADMIN_USERNAME=admin
      - ADMIN_PASSWORD=admin
      - EMBY_HOST_PORT=http://172.17.0.1:8096
      - EMBY_API_KEY=
      - IMAGE_CACHE_POLICY=3
```
## 更新说明

## 注意事项
