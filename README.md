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
<!-- 最后更新时间 Sat Dec 12 2026 06:52:45 GMT+0800 (China Standard Time) -->
1. [官方回应学生盛2碗米饭被批违纪](https://www.zhihu.com/search?q=%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%AD%A6%E7%94%9F%E7%9B%9B2%E7%A2%97%E7%B1%B3%E9%A5%AD%E8%A2%AB%E6%89%B9%E8%BF%9D%E7%BA%AA)
1. [内塔尼亚胡下台](https://www.zhihu.com/search?q=%E5%86%85%E5%A1%94%E5%B0%BC%E4%BA%9A%E8%83%A1%E4%B8%8B%E5%8F%B0)
1. [腾讯音乐被曝流失6400万月活](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E8%A2%AB%E6%9B%9D%E6%B5%81%E5%A4%B16400%E4%B8%87%E6%9C%88%E6%B4%BB)
1. [高校通报师生互扇巴掌](https://www.zhihu.com/search?q=%E9%AB%98%E6%A0%A1%E9%80%9A%E6%8A%A5%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E5%B7%B4%E6%8E%8C)
1. [黄仁勋年薪被降至1美元](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%B9%B4%E8%96%AA%E8%A2%AB%E9%99%8D%E8%87%B31%E7%BE%8E%E5%85%83)
1. [曝OpenAI解散数学团队](https://www.zhihu.com/search?q=%E6%9B%9DOpenAI%E8%A7%A3%E6%95%A3%E6%95%B0%E5%AD%A6%E5%9B%A2%E9%98%9F)
1. [山东艺考被曝多名考生被剪睫毛](https://www.zhihu.com/search?q=%E5%B1%B1%E4%B8%9C%E8%89%BA%E8%80%83%E8%A2%AB%E6%9B%9D%E5%A4%9A%E5%90%8D%E8%80%83%E7%94%9F%E8%A2%AB%E5%89%AA%E7%9D%AB%E6%AF%9B)
1. [谷爱凌梁杰财事件发声被指翻车](https://www.zhihu.com/search?q=%E8%B0%B7%E7%88%B1%E5%87%8C%E6%A2%81%E6%9D%B0%E8%B4%A2%E4%BA%8B%E4%BB%B6%E5%8F%91%E5%A3%B0%E8%A2%AB%E6%8C%87%E7%BF%BB%E8%BD%A6)
1. [TGA2026](https://www.zhihu.com/search?q=TGA2026)
1. [中央决定明年继续提高养老金](https://www.zhihu.com/search?q=%E4%B8%AD%E5%A4%AE%E5%86%B3%E5%AE%9A%E6%98%8E%E5%B9%B4%E7%BB%A7%E7%BB%AD%E6%8F%90%E9%AB%98%E5%85%BB%E8%80%81%E9%87%91)
1. [GTA6获TGA年度最佳游戏](https://www.zhihu.com/search?q=GTA6%E8%8E%B7TGA%E5%B9%B4%E5%BA%A6%E6%9C%80%E4%BD%B3%E6%B8%B8%E6%88%8F)
1. [黄仁勋第三次接受国会问询](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E7%AC%AC%E4%B8%89%E6%AC%A1%E6%8E%A5%E5%8F%97%E5%9B%BD%E4%BC%9A%E9%97%AE%E8%AF%A2)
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
