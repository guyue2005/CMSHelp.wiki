# Cloud Media Sync 帮助说明
Docker 地址:[`cloud-media-sync`](https://hub.docker.com/r/imaliang/cloud-media-sync)
## 简介
cloud-media-sync（CMS）--- 云端媒体库同步工具

> 监控`115`文件夹，生成`emby`可以识别的`strm`文件，支持增量，支持`emby302`。

> 本项目基于 [`python-115`](https://github.com/ChenyangGao/web-mount-packs)，懂代码的可以看看，非常强大。

> 致谢：`尽贫·禁评` `DDSRem`

> 致谢：`Black_Plum` `HuLuXi` `ruanchenhui`提供相关容器安装环境教程

> [!Tip]
> 不要相信任何的咸鱼卖CMS，或者部署CMS的，本程序没有授权给任何人销售。
 
> CMS 唯一TG的群 [**TG反馈群⁠**](https://t.me/+v08KwCO7jH0xNjZl)

## 主要功能

1. 全量同步 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/4.%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5#%E5%85%A8%E9%87%8F%E5%90%8C%E6%AD%A5)
2. 增量同步（全自动，依赖115生活事件，也就是说你必须打开最近记录）说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/4.%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5#%E5%A2%9E%E9%87%8F%E5%90%8C%E6%AD%A5)
3. 监控上传（只上传emby生成的标准格式的媒体图片）说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/5.%E4%B8%8A%E4%BC%A0%E4%B8%8E%E6%95%B4%E7%90%86#%E7%9B%91%E6%8E%A7%E4%B8%8A%E4%BC%A0)
4. 自动整理（依赖[**MoviePilot**⁠](https://github.com/jxxghp/MoviePilot)进行媒体识别，只进行媒体整理和重命名，不会刮削图片和`nfo`）说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/6.%E4%B8%8A%E4%BC%A0%E4%B8%8E%E6%95%B4%E7%90%86#%E8%87%AA%E5%8A%A8%E6%95%B4%E7%90%86)
5. emby302（集成的[**emby2Alist⁠**](https://github.com/bpking1/embyExternalUrl/tree/main/emby2Alist)）
6. 企业微信菜单交互 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/8.%E6%B6%88%E6%81%AF%E9%85%8D%E7%BD%AE#%E4%BC%81%E4%B8%9A%E5%BE%AE%E4%BF%A1%E9%85%8D%E7%BD%AE)
7. 115扫码登录 说明查看 [`WIki`](https://github.com/guyue2005/CMSHelp/wiki/7.-%E6%A0%B8%E5%BF%83%E9%85%8D%E7%BD%AE#115%E8%B4%A6%E5%8F%B7)
8. 转存下载（支持115分享、磁力、ed2k、阿里云盘分享（会自动秒传到115））说明查看 [`WIki`](https://github.com/guyue2005/CMSHelp/wiki/3.%E8%BD%AC%E5%AD%98%E4%B8%8B%E8%BD%BD)
9. 热门订阅（支持订阅tg的115或阿里云资源频道）说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/1.%E7%83%AD%E9%97%A8%E6%8E%A8%E8%8D%90)
10. 入库通知 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/7.-%E6%A0%B8%E5%BF%83%E9%85%8D%E7%BD%AE#emby%E5%85%A5%E5%BA%93%E5%88%B7%E6%96%B0)
> [!NOTE]
> 特点：生成拥有最快起播速度的strm直连；增量同步采用115生活事件，只需要请求一次接口就能知晓所有变动；自动整理会使用115的接口进行批量的重命名和移动；故已经最大程度的减少了对115接口的请求次数，减小风控几率。

> [!TIP]
> 使用增量同步前，必须执行完成一次全量同步

> [!WARNING]
> 注：cms地址： [`http://127.0.0.1:9527⁠`](http://127.0.0.1:9527/) 、emby302地址为： [`http://127.0.0.1:9096⁠`](http://127.0.0.1:9096/)<br>
注：如果你发现无法增量同步，请先看一下115生活事件里是否有记录，没有就不会同步。说明查看 [Wiki](https://github.com/guyue2005/CMSHelp/wiki/9.%E4%BD%BF%E7%94%A8%E4%B8%AD%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98#115%E7%94%9F%E6%B4%BB%E4%BA%8B%E4%BB%B6)

## 安装步骤 
1. 创建cms文件夹
2. cms文件夹下创建cms.yml文件，内容如下

> Docker Compose 安装

<details>
<summary>点击展开YML内容</summary>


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
      - CMS_API_TOKEN=cloud_media_sync
      - EMBY_HOST_PORT=http://172.17.0.1:8096
      - EMBY_API_KEY=xxx
      - IMAGE_CACHE_POLICY=3
      - DONATE_CODE=CMS_XXX_XXX
    networks:
      - cms-networks

networks:
  cms-networks:
    driver: bridge

```

</details>

>Docker CLI 安装

 使用 docker run -itd 命令

<details>
<summary>点击展开命令内容</summary>

```yaml
docker run -itd \
  --name cloud-media-sync \
  --privileged \
  -p 9527:9527 \
  -p 9096:9096 \
  -v ./config:/config \
  -v ./logs:/logs \
  -v ./cache:/var/cache/nginx/emby \
  -v /data/media:/media \
  -e PUID=0 \
  -e PGID=0 \
  -e UMASK=022 \
  -e TZ=Asia/Shanghai \
  -e RUN_ENV=online \
  -e ADMIN_USERNAME=admin \
  -e ADMIN_PASSWORD=admin \
  -e EMBY_HOST_PORT=http://172.17.0.1:8096 \
  -e EMBY_API_KEY= \
  -e IMAGE_CACHE_POLICY=3 \
  -e CMS_API_TOKEN=cloud_media_sync \
  -e CDONATE_CODE=CMS_XXX_XXX \
  --network cms-networks \
  imaliang/cloud-media-sync:latest
```

</details>

| 环境变量              | 示例值                              | 是否必填 | 描述                                                                                             |
|-----------------------|-------------------------------------|----------|--------------------------------------------------------------------------------------------------|
| `ADMIN_USERNAME`       | `admin`                             | 是       | 账号                                                                                            |
| `ADMIN_PASSWORD`       | `admin`                             | 是       | 密码                                                                                            |
| `CMS_API_TOKEN`        | `cloud_media_sync`                  | 否       | cms 的 api token                                                                                            |
| `EMBY_HOST_PORT`       | `http://172.17.0.1:8096`           | 是       | EMBY地址                                                                                         |
| `EMBY_API_KEY`         | —                                   | 是       | EMBY_API_KEY  说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E4%BD%BF%E7%94%A8%E4%B8%AD%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98#%E8%8E%B7%E5%8F%96api%E5%AF%86%E5%8C%99)                                                                                   |
| `IMAGE_CACHE_POLICY`   | `3`                                 | 是       | EMBY图片缓存策略, 包括主页、详情页、图片库的原图。<br>0: 不同尺寸设备共用一份缓存，先访问先缓存，空间占用最小，但存在小屏先缓存大屏看的图片模糊问题。<br>1: 不同尺寸设备分开缓存，空间占用适中，命中率低下，但契合 emby 的图片缩放处理。<br>2: 不同尺寸设备共用一份缓存，空间占用最大，移除 emby 的缩放参数，直接原图高清显示。<br>3: 关闭 nginx 缓存功能，已缓存文件不做处理。 |
| `DONATE_CODE`   |  `CMS_XXX_XXX`                                 | 是       | 注意：用于激活pro功能，只允许单设备激活，多ip多设备激活次数过多会封捐赠码       |
| `IS_HK_VP`        | `1`                  | 否       | 用于指定是否为香港VPS, IS_HK_VPS=1 为香港VPS（不是不需要加）                                                                                            |

如果你熟悉[`emby2Alist`](https://github.com/bpking1/embyExternalUrl/tree/main/emby2Alist)，可以创建 `config/constant.js` 进行高级配置，优先级高于 `EMBY_HOST_PORT`、`EMBY_API_KEY`、`IMAGE_CACHE_POLICY`，小白请忽略。

3. 运行 

```yaml 
docker-compose -f cms.yml up -d 
```
   - 等待部署完成

4. ⚠️ 访问 [`http://127.0.0.1:9527⁠`](http://127.0.0.1:9527/) 进行 `核心配置` 说明查看 [[Wiki]](https://github.com/guyue2005/CMSHelp/wiki/7.-%E6%A0%B8%E5%BF%83%E9%85%8D%E7%BD%AE)，扫码登录115，完成strm配置

5. 配置全量同步参数，并执行全量同步 说明查看 [Wiki](https://github.com/guyue2005/CMSHelp/wiki/4.%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5#%E5%85%A8%E9%87%8F%E5%90%8C%E6%AD%A5)

   - 如果你的媒体库不在一个文件夹里，就执行多次全量同步，一定要第一个文件夹同步完成后再执行下一个。
   - 一个文件夹只需要执行全量同步成功一次即可

> [!WARNING]
> 建议先测试一个小库，彻底搞懂怎么玩后再同步大库。

6. 全量同步完后，之后关于你同步的文件夹里的变动由增量同步完成
   - 由于增量同步依赖115生活事件，所以无法同步文件重命名，不过文件重命名后并不影响直连的获取，所以影响不大。

7. emby入库通知
   - URL: http://172.17.0.1:9527/api/emby/webhook?token=cloud_media_sync 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/7.-%E6%A0%B8%E5%BF%83%E9%85%8D%E7%BD%AE#emby%E5%85%A5%E5%BA%93%E9%80%9A%E7%9F%A5)
   - 请求内容类型: `application/json`

> [!IMPORTANT]
> Events: 勾选媒体`添加`、`删除`

## 其他安装教程

> [!TIP]
> 找到合适你的安装教程,持续更新中
 
   - 群晖NAS 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E5%AE%B9%E5%99%A8%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B#%E7%BE%A4%E6%99%96nas)
   - 威联通 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E5%AE%B9%E5%99%A8%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B#%E5%A8%81%E8%81%94%E9%80%9Anas)
   - Portainer 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E5%AE%B9%E5%99%A8%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B#portainer-%E5%AE%89%E8%A3%85)
   - 1panel 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E5%AE%B9%E5%99%A8%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B#1panel)
   - 绿联 说明查看 [`Wiki`](https://github.com/guyue2005/CMSHelp/wiki/9.%E5%AE%B9%E5%99%A8%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B#%E7%BB%BF%E8%81%94)

## 更新说明

> 可以使用watchtower 来更新所有的容器
```yaml 
docker run -d \
  --name watchtower \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --schedule "0 */2 * * *"
```

> 手动更新命令
```yaml 
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower -cR cloud-media-sync
```

## 注意事项
> [!TIP]
> CMS运行全量之前，提前安装好`Emby`服务端 和[`Emby神医助手`](https://github.com/sjtuross/StrmAssistant),以及[`MoviePilot`](https://github.com/jxxghp/MoviePilot)
