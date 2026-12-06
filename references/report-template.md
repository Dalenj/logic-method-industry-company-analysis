# 报告模板：结构化 HTML 骨架（逻辑法行业企业分析）

> 本文件是 `逻辑法行业企业分析`（`logic-method-industry-company-analysis`）的交付层模板。
> 逻辑法三条法则在模板中的落点：**递进律** → 章节之间的依赖顺序；**反证律** → 第四节（变量与反向证伪）；**收敛律** → 开篇结论卡 + 结尾收口（两处必须一致）。

复制以下骨架改写。占位符统一写作 `【填】`，**禁止用编造的数字填充**。

要求：
- 单文件自包含，无外链依赖；如需图表用内联 SVG 或 ECharts CDN（`cdn.jsdelivr.net`）。
- 中国股市配色：**涨=红、跌=绿**。货币默认 ¥。
- 事实与推断分区；推断必须标「推断」。
- **结论必须出现两次**（开篇结论卡 + 结尾授信判断卡），两处一致。
- 两个版本：**A. 行业版**（六步法全流程）；**B. 单主体版**（授信审前，量价 + 竞争力 + 优劣势为主线）。按需裁剪，不必全用。

---

## A. 行业版骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>【填：行业名称】情况分析</title>
<style>
  :root{--bg:#f5f6f8;--card:#fff;--ink:#1f2430;--sub:#5b6472;--line:#e3e6ec;--red:#c0392b;--green:#1e8449;--blue:#1d6fb8;--amber:#b7791f;}
  *{box-sizing:border-box;}
  body{margin:0;padding:32px 16px 64px;background:var(--bg);color:var(--ink);
    font-family:"PingFang SC","Microsoft YaHei",-apple-system,sans-serif;line-height:1.75;}
  .wrap{max-width:980px;margin:0 auto;}
  header{background:linear-gradient(135deg,#232a38,#3a4356);color:#fff;border-radius:16px;padding:26px 30px;margin-bottom:20px;}
  header h1{margin:0 0 8px;font-size:22px;}
  header .meta{font-size:13px;color:#c3cbd8;line-height:1.9;}
  .card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:22px 26px;margin-bottom:16px;}
  .card h2{margin:0 0 14px;font-size:17px;display:flex;align-items:center;gap:10px;}
  .card h2::before{content:"";width:5px;height:18px;border-radius:3px;background:var(--red);}
  .verdict{background:#fff8f6;border:1px solid #f0d5cf;border-radius:12px;padding:18px 22px;}
  .verdict .big{font-size:17px;font-weight:600;color:#232a38;}
  .verdict ol{margin:10px 0 0;padding-left:20px;}
  .tag{display:inline-block;font-size:12px;font-weight:600;padding:2px 10px;border-radius:999px;vertical-align:2px;}
  .tag.pass{background:#e8f6ee;color:#1e8449;border:1px solid #bfe3ce;}
  .tag.cond{background:#fdf6e3;color:#8a6410;border:1px solid #ecd9a6;}
  .tag.care{background:#fdecea;color:#a93226;border:1px solid #f0c4bd;}
  table{width:100%;border-collapse:collapse;font-size:13.5px;}
  th,td{border:1px solid var(--line);padding:9px 11px;text-align:left;vertical-align:top;}
  th{background:#f7f8fa;font-weight:600;}
  .infer{font-size:12.5px;color:#8a93a1;background:#f7f8fa;border-left:3px solid #c4ccd6;padding:8px 12px;border-radius:0 8px 8px 0;margin-top:10px;}
  .warn{background:#fdf3f2;border:1px solid #f3d6d2;border-radius:10px;padding:14px 18px;font-size:13.5px;}
  .miss{background:#fff7e6;border:1px solid #f0dcb4;border-radius:10px;padding:14px 18px;font-size:13.5px;}
  footer{text-align:center;color:#9aa3b0;font-size:12.5px;margin-top:24px;}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <h1>【填：XX 行业情况分析】</h1>
    <div class="meta">
      <b>报告类型：</b>行业调研　|　<b>数据截止：</b>【填日期】<br>
      <b>编制口径：</b>【填：行业边界、地域、统计口径、时间区间】
    </div>
  </header>

  <!-- ① 结论 -->
  <div class="card">
    <h2>结论</h2>
    <div class="verdict">
      <div class="big">【填：一句话结论，不下承诺性断言】</div>
      <ol>
        <li>【核心依据一，带来源】</li>
        <li>【核心依据二，带来源】</li>
        <li>【核心依据三，带来源】</li>
      </ol>
    </div>
  </div>

  <!-- ② 口径 -->
  <div class="card">
    <h2>一、口径界定与主体说明</h2>
    <p>【填：行业定义与边界；统计口径来源；地域与时间区间；为什么这么切】</p>
  </div>

  <!-- ③ 为什么存在 -->
  <div class="card">
    <h2>二、为什么存在：驱动因素</h2>
    <table>
      <tr><th style="width:110px;">驱动力</th><th>现状与证据</th><th style="width:180px;">来源</th></tr>
      <tr><td>技术</td><td>【填】</td><td>【填】</td></tr>
      <tr><td>政策</td><td>【填】</td><td>【填】</td></tr>
      <tr><td>需求</td><td>【填】</td><td>【填】</td></tr>
    </table>
    <p><b>反向自问：</b>哪一股驱动力消失，这个行业就不成立？【填】</p>
  </div>

  <!-- ④ 钱在哪 + 谁的天下 -->
  <div class="card">
    <h2>三、钱在哪里 · 谁的天下</h2>
    <p><b>产业链利润分布：</b>【填】</p>
    <p><b>为什么利润落在这里：</b>【填：壁垒 / 规模 / 定价权 / 渠道】</p>
    <p><b>竞争结构：</b>【填：赢家通吃 或 分散竞争】【谁会赢，为什么】</p>
  </div>

  <!-- ⑤ 变量与反向证伪 ★必写 -->
  <div class="card">
    <h2>四、关键变量与反向证伪</h2>
    <table>
      <tr><th style="width:200px;">关键变量</th><th>若反向变化会怎样</th><th style="width:180px;">观察信号</th></tr>
      <tr><td>【变量 1】</td><td>【填】</td><td>【填】</td></tr>
      <tr><td>【变量 2】</td><td>【填】</td><td>【填】</td></tr>
      <tr><td>【变量 3】</td><td>【填】</td><td>【填】</td></tr>
    </table>
  </div>

  <!-- ⑥ 判断 -->
  <div class="card">
    <h2>五、判断与建议</h2>
    <p><b>性质判断：</b>【长期机会 / 阶段性风口 / 观察】</p>
    <p><b>建议：</b>【授信或投资口径的结论 + 风险缓释措施】</p>
    <p><b>持续监控的触发点：</b>【列 2–4 条，尽量阈值化】</p>
  </div>

  <!-- ⑦ 来源 -->
  <div class="card">
    <h2>六、数据来源与可信度分层</h2>
    <table>
      <tr><th style="width:120px;">层级</th><th>来源</th><th style="width:160px;">用途</th></tr>
      <tr><td>官方结构化</td><td>【财报 / 公告 / 海关 / 统计】</td><td>骨架数据</td></tr>
      <tr><td>机构报告</td><td>【机构名 + 报告名】</td><td>视角与交叉验证</td></tr>
      <tr><td>已剔除</td><td>【来源】</td><td>剔除理由：【无署名 / 口径矛盾】</td></tr>
    </table>
    <div class="miss" style="margin-top:12px;"><b>未查到项：</b>【列明 + 已查渠道】</div>
    <div class="infer">说明：【列出属于推断的部分，并注明为推断】</div>
  </div>

  <footer>本报告由结构化分析框架生成 · 数据以来源为准 · 不构成投资或授信承诺</footer>
</div>
</body>
</html>
```

---

## B. 单主体版骨架（授信审前用）

**追加的四个组件**（行业版没有的）：

### B1. 结论卡带授信标签

```html
<div class="verdict">
  <div class="big">【一句话结论】</div>
  <p style="margin:10px 0 0;">
    <b>授信支持度：</b><span class="tag cond">有条件支持</span>
    <span style="color:#5b6472;font-size:13px;">（支持 / 有条件支持 / 审慎 / 不建议）</span>
  </p>
  <ol>
    <li>【核心依据一，带数字与来源】</li>
    <li>【核心依据二】</li>
    <li>【核心依据三】</li>
  </ol>
</div>
```

### B2. 量价分析卡（★核心新增）

```html
<div class="card">
  <h2>四、量价拆解：收入到底是「价」还是「量」推的</h2>
  <table>
    <tr><th>产品线</th><th>销量变动</th><th>平均售价变动</th><th>收入变动</th><th>结论</th></tr>
    <tr><td>【填】</td><td>【填，注明口径：按容量GB/按颗】</td><td>【填】</td><td>【填】</td><td>【填】</td></tr>
  </table>

  <p style="margin-top:12px;"><b>量价象限定位：</b>【量价齐升 / 价升量减 / 以价换量 / 量价齐跌】——【为什么不在这格】</p>

  <div class="warn">
    <b>利润的现金含量（必查）：</b>
    归母净利润【填】，经营活动现金流净额【填】；存货【填】（较年初【填】）；
    存货跌价准备【填】（占存货【填】%）。
    → 【判断：利润是「赚来的」还是「浮出来的」】
  </div>
  <div class="infer">三问已答：① 涨价可持续性【填】② 销量下滑原因【填】③ 库存位置【填】</div>
</div>
```

### B2.5 竞争力深度解剖卡（仅「中间环节企业」需要，放在 B3 之前）

对象：模组厂、代工厂、加工厂、分销商、集成商——不掌握核心要素、夹在上下游之间的公司。
**直接跨到 B3 打分 = 用体温解释发烧。**

```html
<div class="card">
  <h2>五、竞争力深度解剖：这个环节为什么存在</h2>

  <p><b>存在性三问：</b></p>
  <table>
    <tr><th style="width:230px;">问题</th><th>答案与理由</th></tr>
    <tr><td>上游能不能自己干？</td><td>【能 / 部分能但不经济 / 不能 —— 为什么】</td></tr>
    <tr><td>下游能不能自己干？</td><td>【能 / 不能 —— 为什么】</td></tr>
    <tr><td>中间能不能被跳过？</td><td>【能 / 不能 —— 为什么】</td></tr>
  </table>
  <div class="infer">三问都答「能」＝ 这个环节没有护城河，利润是暂时的；至少一问答「不能」＝ 护城河只能长在那一问上。</div>

  <p style="margin-top:14px;"><b>它赚的是哪三笔钱：</b>加工费【填】／风险溢价【填】／交易价差【填】。
  <br>→ 用<b>周期底部毛利率</b>反推：底部趋近 0 ＝ 主要赚风险溢价；底部仍有两位数 ＝ 技术或价差溢价是真的。</p>

  <p style="margin-top:14px;"><b>五层解剖（L0 是结果，L1–L5 才是原因）：</b></p>
  <table>
    <tr><th style="width:150px;">层级</th><th>本案例事实（必须有数字）</th><th style="width:90px;">是否护城河</th></tr>
    <tr><td>L0 表象（规模/客户/品牌）</td><td>【填——但必须追问「凭什么守得住」】</td><td>否（结果）</td></tr>
    <tr><td>L1 配额权<br><span style="font-size:12px;color:#5b6472;">不付预付款能否拿到货</span></td><td>【预付款规模、LTA 金额与年限、供应商集中度】</td><td>【是/否】</td></tr>
    <tr><td>L2 择时<br><span style="font-size:12px;color:#5b6472;">何时囤、囤多少</span></td><td>【存货/总资产 5 年曲线，对照行业价格】</td><td>【是/否】</td></tr>
    <tr><td>L3 传导<br><span style="font-size:12px;color:#5b6472;">提价快、降价慢</span></td><td>【毛利率对价格变动的弹性与时滞、直销占比】</td><td>【是/否】</td></tr>
    <tr><td>L4 不被绕过性<br><span style="font-size:12px;color:#5b6472;">上游敢断你、下游能换你吗</span></td><td>【自研占比、认证壁垒、切换成本】</td><td>【是/否】</td></tr>
    <tr><td>L5 周期体质<br><span style="font-size:12px;color:#5b6472;">活不活得下来</span></td><td>【净现比、存货周转天数、底部融资弹药】</td><td>【是/否】</td></tr>
  </table>

  <div class="warn" style="margin-top:12px;">
    <b>配额权 / 长协的符号会翻转：</b>周期上行＝印钞权，周期下行＝成本枷锁（锁量不锁价）。<b>两头都要写。</b>
  </div>

  <p style="margin-top:14px;"><b>董事长八问（答不出来的，说明还只是公开信息摘要）：</b>
  配额怎么保 ／ 何时囤何时停 ／ 自研能否跟上平台窗口 ／ 哪个客户明年会死 ／ 周期向下靠什么不死 ／ 高毛利占比能否提高 ／ 产能是否区域化 ／ 要不要往下游走（<b>往上走不可能，那需要晶圆厂</b>）。</p>
</div>
```

### B3. 九维竞争力卡（★核心新增）

```html
<div class="card">
  <h2>五、核心竞争力定位：靠什么活着，别人为什么抢不走</h2>
  <table>
    <tr><th style="width:110px;">维度</th><th style="width:70px;">评分</th><th>一句话依据（必须有事实）</th><th style="width:150px;">是否护城河</th></tr>
    <tr><td>技术/研发</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>产品结构</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>客户与认证</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>成本与规模</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>供应链</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>渠道与品牌</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>财务质量</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>治理与股东</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
    <tr><td>政策与区位</td><td>【1–5】</td><td>【填】</td><td>【是 / 否】</td></tr>
  </table>

  <p style="margin-top:12px;"><b>收敛结论（必写）：</b>核心竞争力落在【第 __ 维】，原因是【填】。
  其余维度中，【列 2–3 个】<b>不构成护城河</b>。</p>
  <p><b>关键一问：</b>这些护城河是否足以支撑授信？还是只是行业普涨带来的账面繁荣？【填】</p>
</div>
```

### B4. 授信优劣势卡（★核心新增）

```html
<div class="card">
  <h2>七、银行授信视角：优劣势与结论</h2>
  <table>
    <tr><th style="width:50%;">优势（支持授信的事实）</th><th>劣势（限制授信的事实）</th></tr>
    <tr>
      <td>
        1. 【产业链位置，带事实】<br>
        2. 【客户结构，带数字】<br>
        3. 【盈利能力，带数字】<br>
        4. 【股东背景 / 抵质押物】<br>
        5. 【政策卡位或区位】
      </td>
      <td>
        1. 【周期性敞口，带数字】<br>
        2. 【存货 / 应收敞口，带数字】<br>
        3. 【客户或供应商集中度，带数字】<br>
        4. 【现金流 / 杠杆，带数字】<br>
        5. 【治理 / 控制权 / 减持】
      </td>
    </tr>
  </table>

  <p style="margin-top:14px;"><b>授信结论：</b><span class="tag cond">【支持 / 有条件支持 / 审慎 / 不建议】</span></p>
  <p><b>额度结构建议：</b>【流动资金贷款 / 银承 / 保函 / 项目贷 —— 各配多少、为什么】</p>
  <p><b>缓释措施：</b>【抵押、保证、账户监管、期限与回款周期匹配】</p>
  <p><b>监控触发点（阈值化）：</b></p>
  <table>
    <tr><th style="width:240px;">指标</th><th style="width:160px;">阈值</th><th>动作</th></tr>
    <tr><td>【如：综合毛利率】</td><td>【连续两季低于 __%】</td><td>【触发重新评估 / 压降额度】</td></tr>
    <tr><td>【如：存货周转天数】</td><td>【超过 __ 天】</td><td>【追加担保或压缩授信】</td></tr>
    <tr><td>【如：经营现金流净额】</td><td>【连续两季为负】</td><td>【暂停新增授信】</td></tr>
  </table>
</div>
```

### B5. 结尾收口（把结论再说一遍，必须与开篇一致）

```html
<div class="card">
  <h2>九、结论收口</h2>
  <div class="verdict">
    <div class="big">【与开篇完全一致的一句话结论】</div>
    <p style="margin:10px 0 0;">【授信支持度 + 一句话理由 + 最需要盯的一个变量】</p>
  </div>
</div>
```

---

## 填写顺序提醒

1. 先写**结论**（写不出来说明认知不够）。
2. 再写**量价**与**竞争力**（单主体版的两根支柱）。
3. 然后写**优劣势两栏**（把前面事实翻译成授信语言）。
4. 最后回填其余章节，收口一节重述结论。

**不要从第一节按顺序边查边写。**

## 篇幅控制

- 行业报告：3–5 屏内，宁少勿凑。
- 单主体分析：表格优先，叙述从简；量价、竞争力、优劣势三节不可省。
- 清单型章节（量价、优劣势、竞争力）**不要求「递进」**，只要求**有事实、有收敛**。
