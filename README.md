<div align="center">

# 知乎热搜榜

知乎不提供历史热搜。这个仓库从 **2020-11-24** 起每小时抓一次，按天存下来。

两千多天 · 五万多条 · 可按日翻 · 可按词搜

**[打开在线浏览](https://qcmuu.github.io/zhihu-trending-top-search/)**

[![ci](https://github.com/qcmuu/zhihu-trending-top-search/actions/workflows/ci.yml/badge.svg)](https://github.com/qcmuu/zhihu-trending-top-search/actions)
[![pages](https://img.shields.io/badge/demo-在线浏览-9c1c16)](https://qcmuu.github.io/zhihu-trending-top-search/)
[![license](https://img.shields.io/github/license/qcmuu/zhihu-trending-top-search)](LICENSE)

<p>
  <a href="https://qcmuu.github.io/zhihu-trending-top-search/"><img src="docs/preview-browse.png" width="48%" alt="按日期浏览某一天的热搜" /></a>
  <a href="https://qcmuu.github.io/zhihu-trending-top-search/"><img src="docs/preview-search.png" width="48%" alt="检索「疫情」命中 779 次" /></a>
</p>

</div>

Hourly archive of Zhihu search trends since 2020-11-24. Browse any day, or search which days a keyword hit the list.

## 今日热搜

<!-- BEGIN -->
<!-- 最后更新时间 Wed Dec 16 2026 11:28:06 GMT+0800 (China Standard Time) -->
1. [中美元首迈阿密会晤](https://www.zhihu.com/search?q=%E4%B8%AD%E7%BE%8E%E5%85%83%E9%A6%96%E8%BF%88%E9%98%BF%E5%AF%86%E4%BC%9A%E6%99%A4)
1. [山东三家肉企被曝病猪进场](https://www.zhihu.com/search?q=%E5%B1%B1%E4%B8%9C%E4%B8%89%E5%AE%B6%E8%82%89%E4%BC%81%E8%A2%AB%E6%9B%9D%E7%97%85%E7%8C%AA%E8%BF%9B%E5%9C%BA)
1. [家长群接龙驱逐9岁骨折学生](https://www.zhihu.com/search?q=%E5%AE%B6%E9%95%BF%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E9%AA%A8%E6%8A%98%E5%AD%A6%E7%94%9F)
1. [中科院官网撤下陈学思等两名院士简历](https://www.zhihu.com/search?q=%E4%B8%AD%E7%A7%91%E9%99%A2%E5%AE%98%E7%BD%91%E6%92%A4%E4%B8%8B%E9%99%88%E5%AD%A6%E6%80%9D%E7%AD%89%E4%B8%A4%E5%90%8D%E9%99%A2%E5%A3%AB%E7%AE%80%E5%8E%86)
1. [G20晚宴菜单曝光](https://www.zhihu.com/search?q=G20%E6%99%9A%E5%AE%B4%E8%8F%9C%E5%8D%95%E6%9B%9D%E5%85%89)
1. [2026 重新认识一下](https://www.zhihu.com/search?q=2026%20%E9%87%8D%E6%96%B0%E8%AE%A4%E8%AF%86%E4%B8%80%E4%B8%8B)
1. [英伟达抹去黄仁勋回归以来涨幅](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8A%B9%E5%8E%BB%E9%BB%84%E4%BB%81%E5%8B%8B%E5%9B%9E%E5%BD%92%E4%BB%A5%E6%9D%A5%E6%B6%A8%E5%B9%85)
1. [DeepSeek V4.1 Flash 更新](https://www.zhihu.com/search?q=DeepSeek%20V4.1%20Flash%20%E6%9B%B4%E6%96%B0)
1. [冯骥称GPT6.3强到惨绝人寰](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E7%A7%B0GPT6.3%E5%BC%BA%E5%88%B0%E6%83%A8%E7%BB%9D%E4%BA%BA%E5%AF%B0)
1. [漳州要求办白事提前5天报备](https://www.zhihu.com/search?q=%E6%BC%B3%E5%B7%9E%E8%A6%81%E6%B1%82%E5%8A%9E%E7%99%BD%E4%BA%8B%E6%8F%90%E5%89%8D5%E5%A4%A9%E6%8A%A5%E5%A4%87)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [偷骑同学电动车身亡车主被判赔](https://www.zhihu.com/search?q=%E5%81%B7%E9%AA%91%E5%90%8C%E5%AD%A6%E7%94%B5%E5%8A%A8%E8%BD%A6%E8%BA%AB%E4%BA%A1%E8%BD%A6%E4%B8%BB%E8%A2%AB%E5%88%A4%E8%B5%94)
<!-- END -->

按天的 Markdown 在 [archives](./archives)，机器可读的 JSON 在 [raw](./raw)。缺了哪些天写在 [archives/MISSING.md](./archives/MISSING.md)，目前大约 20 天，补不回来。

## 数据长什么样

`raw/2020-11-24.json` 一类，一天一个文件：

```json
[
  { "query": "嫦娥五号", "display_query": "嫦娥五号发射成功" }
]
```

`display_query` 是榜上那行字，`query` 是点进去搜的词。同一天里按 `display_query` 去重。一天会采很多次，文件是并集，不是某一小时的完整排名快照。

静态站用的是 [web/index.json](./web/index.json)：按日期压成 `[display_query, query]`，数组下标就是当天顺序。浏览器一次性加载，检索在本地做。

## 采集

GitHub Actions 每小时跑一次。先拉 `recommend_query/v2`，空了再回退 `top_search`。当天的 JSON / 归档是各小时并集；README 里的「今日热搜」只写这一次抓到的榜。日期按上海日历算，不看 runner 时区。

自己跑的话需要 [Deno](https://deno.com/)，然后：

```bash
deno run --allow-net --allow-read --allow-write --import-map=import_map.json mod.ts
deno run --allow-read --allow-write --import-map=import_map.json build_index.ts
```

Fork 之后打开 Actions 即可继续采。静态站没有后端，把 `web/` 丢到任意静态托管就能用。

## 来源

采集思路来自 [justjavac/zhihu-trending-top-search](https://github.com/justjavac/zhihu-trending-top-search)。本仓库在归档之外加了可检索的静态站。

同系列：

- [知乎热门话题](https://github.com/justjavac/zhihu-trending-hot-questions)
- [知乎热门视频](https://github.com/justjavac/zhihu-trending-hot-video)
- [微博热搜榜](https://github.com/justjavac/weibo-trending-hot-search)

## License

[MIT](LICENSE)
