# 8.2-<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>抹山集 × 王者荣耀 · 峡谷解腻挑战赛</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap" rel="stylesheet">
<style>
:root {
  --brand: #3b6b2a;
  --brand-light: #8dc078;
  --brand-dark: #26441c;
  --gold: #f5a623;
  --bg: #fbf7f2;
  --card: #ffffff;
  --text: #2c2c2c;
  --text-light: #8b8b8b;
  --radius: 16px;
  --shadow: 0 2px 12px rgba(0,0,0,.06);
}
* { margin:0; padding:0; box-sizing:border-box; }
body {
  font-family: 'Noto Sans SC', -apple-system, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
  padding-bottom: 40px;
}
.header {
  background: linear-gradient(160deg, var(--brand-dark) 0%, var(--brand) 100%);
  padding: 36px 20px 48px;
  text-align: center;
  position: relative;
  overflow: hidden;
}
.header::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 20% 80%, rgba(141,192,120,.12) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(245,166,35,.08) 0%, transparent 40%);
  pointer-events:none;
}
.header-pattern {
  position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,.03) 1px, transparent 1px);
  background-size: 40px 40px;
  pointer-events:none;
}
.header-top {
  display: flex; align-items: center; justify-content: center; gap: 8px;
  position: relative; z-index: 2; margin-bottom: 16px;
}
.brand-tag { font-size: 13px; font-weight: 500; color: rgba(255,255,255,.85); letter-spacing: 3px; }
.divider-dot { width: 4px; height: 4px; border-radius: 50%; background: var(--gold); }
.game-tag {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: 12px; font-weight: 500; color: var(--gold); letter-spacing: 1px;
}
.game-tag .sword { font-size: 14px; }
.header h1 {
  font-size: clamp(28px, 7vw, 36px); font-weight: 900; color: #fff;
  line-height: 1.2; position: relative; z-index: 2; letter-spacing: 2px;
}
.header h1 em {
  font-style: normal;
  background: linear-gradient(135deg, var(--brand-light), var(--gold));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
}
.header-sub { font-size: 13px; color: rgba(255,255,255,.6); margin-top: 6px; position: relative; z-index: 2; letter-spacing: 1px; }
.header-illus {
  position: relative; z-index: 2; margin-top: 20px;
  display: flex; justify-content: center; gap: 12px;
}
.header-illus .item {
  background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.12);
  border-radius: 12px; padding: 12px 10px; text-align: center;
  flex: 1; max-width: 90px; backdrop-filter: blur(4px);
}
.header-illus .item.wide { max-width: 110px; }
.header-illus .item .icon { font-size: 24px; margin-bottom: 4px; }
.header-illus .item .label { font-size: 11px; color: rgba(255,255,255,.7); font-weight: 400; }

.container { max-width: 640px; margin: -20px auto 0; padding: 0 16px; position: relative; z-index: 3; }

.section {
  background: var(--card); border-radius: var(--radius); box-shadow: var(--shadow);
  margin-bottom: 14px; overflow: hidden; border: 1px solid rgba(0,0,0,.04);
}
.section-title {
  display: flex; align-items: center; gap: 8px;
  padding: 16px 16px 12px; font-size: 16px; font-weight: 700;
  color: var(--brand-dark); border-bottom: 1px solid #f0f0f0;
}
.section-title .st-icon { font-size: 20px; }
.section-body { padding: 14px 16px 16px; }

.info-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
.tag {
  display: inline-flex; align-items: center; gap: 4px;
  background: #f5f9f3; border: 1px solid #e0e8dc;
  border-radius: 20px; padding: 5px 12px;
  font-size: 12px; color: var(--brand); font-weight: 500;
}
.tag .t-icon { font-size: 14px; }

.flow-steps { display: flex; gap: 6px; margin-top: 10px; }
.flow-step {
  flex: 1; background: #f7faf6; border-radius: 10px;
  padding: 10px 6px; text-align: center; border: 1px solid #e8f0e3;
}
.flow-step .fs-num {
  display: inline-flex; align-items: center; justify-content: center;
  width: 26px; height: 26px; border-radius: 50%;
  background: var(--brand); color: #fff; font-size: 11px; font-weight: 700; margin-bottom: 4px;
}
.flow-step .fs-title { font-size: 12px; font-weight: 600; color: var(--text); }
.flow-step .fs-desc { font-size: 10px; color: var(--text-light); line-height: 1.3; margin-top: 2px; }
.flow-step.highlight { background: #e8f0e3; border-color: var(--brand-light); }
.flow-step.highlight .fs-num { background: var(--gold); color: #fff; }

.zone-list { display: flex; flex-direction: column; gap: 10px; }
.zone-item {
  display: flex; gap: 12px; background: #f9fbf8;
  border-radius: 12px; padding: 12px; border: 1px solid #eef3ea;
}
.zone-icon {
  width: 44px; height: 44px; border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 22px; flex-shrink: 0;
}
.zone-icon.z1 { background: linear-gradient(135deg,#e8f0e3,#c8dcc0); }
.zone-icon.z2 { background: linear-gradient(135deg,#fef3c7,#fde68a); }
.zone-info { flex: 1; min-width: 0; }
.zone-info .z-name { font-size: 14px; font-weight: 600; color: var(--text); }
.zone-info .z-desc { font-size: 12px; color: var(--text-light); line-height: 1.5; margin-top: 2px; }
.zone-info .z-items { margin-top: 4px; }
.zone-info .z-items li { font-size: 11px; color: var(--text); padding-left: 14px; position: relative; line-height: 1.6; list-style: none; }
.zone-info .z-items li::before { content: '·'; position: absolute; left: 0; color: var(--brand); font-weight: 700; }

.info-row { display: flex; align-items: flex-start; padding: 10px 0; border-bottom: 1px solid #f0f5ee; }
.info-row:last-child { border-bottom: none; }
.info-label { flex: 0 0 72px; font-size: 12px; font-weight: 600; color: var(--brand); }
.info-value { font-size: 13px; color: var(--text); flex: 1; }

.sub-title { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 8px; display: flex; align-items: center; gap: 6px; }

.price-tbl { width: 100%; border-collapse: collapse; font-size: 13px; margin-top: 6px; }
.price-tbl th { background: var(--brand); color: #fff; padding: 7px 8px; font-weight: 600; text-align: center; font-size: 12px; }
.price-tbl td { padding: 7px 8px; text-align: center; border-bottom: 1px solid #eef5ea; }
.price-tbl tr:nth-child(even) td { background: #f7faf6; }

.prize-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.prize-chip {
  background: #f5f9f3; border: 1px solid #e0e8dc; border-radius: 8px;
  padding: 5px 10px; display: flex; align-items: center; gap: 4px;
  font-size: 12px; color: var(--text);
}
.prize-chip .pc-icon { font-size: 16px; }

.timeline { position: relative; padding-left: 24px; }
.timeline::before {
  content: ''; position: absolute; left: 9px; top: 0; bottom: 0;
  width: 2px; background: #dcecd4;
}
.tl-item { position: relative; margin-bottom: 16px; }
.tl-item::before {
  content: ''; position: absolute; left: -17px; top: 4px;
  width: 12px; height: 12px; border-radius: 50%;
  background: var(--brand); border: 3px solid #dcecd4;
}
.tl-item:last-child { margin-bottom: 0; }
.tl-date { font-size: 11px; font-weight: 500; color: var(--brand); letter-spacing: 1px; }
.tl-text { font-size: 13px; color: var(--text); margin-top: 1px; }
.tl-sub { font-size: 11px; color: var(--text-light); }

.coser-cards { display: flex; flex-direction: column; gap: 8px; }
.coser-card {
  display: flex; gap: 10px; background: #f9fbf8;
  border-radius: 10px; padding: 10px 12px; align-items: flex-start;
  border: 1px solid #eef3ea;
}
.cc-rank {
  flex-shrink: 0; width: 24px; height: 24px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 700; margin-top: 1px;
}
.cc-rank.r1 { background: #fef3c7; color: #92400e; }
.cc-rank.r2 { background: #e0f2fe; color: #1e40af; }
.cc-rank.r3 { background: #f0f7ed; color: var(--brand); }
.cc-rank.r4 { background: #fce7f3; color: #9d174d; }
.cc-info { flex: 1; min-width: 0; }
.cc-info .cc-name { font-size: 13px; font-weight: 600; color: var(--text); }
.cc-info .cc-reason { font-size: 11px; color: var(--text-light); line-height: 1.5; }

.tip-box {
  background: #f0f5ee; border: 1px solid #dcecd4; border-radius: 10px;
  padding: 10px 14px; display: flex; gap: 8px; align-items: flex-start; margin-top: 12px;
}
.tip-box .tip-icon { font-size: 16px; flex-shrink: 0; }
.tip-box .tip-text { font-size: 12px; color: var(--brand); line-height: 1.6; }

.budget-item {
  display: flex; justify-content: space-between; align-items: center;
  padding: 8px 0; border-bottom: 1px solid #f0f5ee; font-size: 13px;
}
.budget-item:last-child { border-bottom: none; }
.budget-item .bi-label { font-weight: 500; color: var(--text); }
.budget-item .bi-label .bi-note { font-size: 11px; color: var(--text-light); font-weight: 400; display: block; }
.budget-item .bi-price { font-weight: 600; color: var(--brand); flex-shrink: 0; margin-left: 12px; }
.budget-item.total { border-top: 2px solid var(--brand); margin-top: 4px; padding-top: 10px; }
.budget-item.total .bi-label { font-weight: 700; color: var(--brand-dark); }
.budget-item.total .bi-price { font-size: 15px; }

@media (max-width: 480px) {
  .header-illus { gap: 8px; }
  .header-illus .item { padding: 8px 6px; max-width: 72px; }
  .header-illus .item.wide { max-width: 90px; }
  .flow-steps { flex-wrap: wrap; }
  .flow-step { min-width: calc(33% - 4px); }
}
</style>
</head>
<body>

<div class="header">
  <div class="header-pattern"></div>
  <div class="header-top">
    <span class="brand-tag">抹山集</span>
    <span class="divider-dot"></span>
    <span class="game-tag"><span class="sword">⚔</span> 王者荣耀</span>
  </div>
  <h1>峡谷解腻<em>挑战赛</em></h1>
  <div class="header-sub">2026.8.2  ·  万达广场中庭</div>
  <div class="header-illus">
    <div class="item">
      <div class="icon">🎮</div>
      <div class="label">王者比赛</div>
    </div>
    <div class="item wide">
      <div class="icon">🎁</div>
      <div class="label">盲盒100%中奖</div>
    </div>
    <div class="item">
      <div class="icon">📸</div>
      <div class="label">Coser合影</div>
    </div>
    <div class="item">
      <div class="icon">☕</div>
      <div class="label">抹茶特饮</div>
    </div>
  </div>
</div>

<div class="container">

<!-- 活动概览 -->
<div class="section">
  <div class="section-title"><span class="st-icon">📋</span> 活动概览</div>
  <div class="section-body">
    <div class="info-tags">
      <span class="tag"><span class="t-icon">📅</span> 8月2日</span>
      <span class="tag"><span class="t-icon">📍</span> 万达广场中庭</span>
      <span class="tag"><span class="t-icon">🎯</span> 品牌展位</span>
      <span class="tag"><span class="t-icon">🔄</span> 拍照发圈抽盲盒</span>
    </div>
    <p style="font-size:13px;color:var(--text-light);line-height:1.7;margin-bottom:12px;">
      万达广场8月2日举办王者荣耀线下赛，抹山集以合作品牌身份在场内设置展位。配置盲盒装置 + 2名Coser全程坐镇，在比赛现场完成品牌曝光、打卡合影与UGC转化。
    </p>
    <div style="font-size:12px;font-weight:500;color:var(--brand);margin-bottom:6px;">用户参与流程</div>
    <div class="flow-steps">
      <div class="flow-step">
        <div class="fs-num">01</div>
        <div class="fs-title">围观比赛</div>
        <div class="fs-desc">商场客流被吸引</div>
      </div>
      <div class="flow-step highlight">
        <div class="fs-num">02</div>
        <div class="fs-title">找Coser合影</div>
        <div class="fs-desc">发小红书/抖音</div>
      </div>
      <div class="flow-step">
        <div class="fs-num">03</div>
        <div class="fs-title">抽盲盒</div>
        <div class="fs-desc">100%中奖</div>
      </div>
    </div>
  </div>
</div>

<!-- 展位规划 -->
<div class="section">
  <div class="section-title"><span class="st-icon">🏪</span> 展位分区规划</div>
  <div class="section-body">
    <div class="zone-list">
      <div class="zone-item">
        <div class="zone-icon z1">🎁</div>
        <div class="zone-info">
          <div class="z-name">A区 · 盲盒装置区</div>
          <div class="z-desc">现有盲盒装置，凭发圈记录抽取</div>
          <ul class="z-items"><li>核销台 + 奖品展示 + 规则立牌</li></ul>
        </div>
      </div>
      <div class="zone-item">
        <div class="zone-icon z2">📸</div>
        <div class="zone-info">
          <div class="z-name">B区 · Coser打卡区</div>
          <div class="z-desc">2名Coser全程在此引导、配合合影</div>
          <ul class="z-items"><li>品牌打卡背景墙 + 补光灯 + 手持牌</li></ul>
        </div>
      </div>
    </div>
    <div class="tip-box">
      <span class="tip-icon">💡</span>
      <span class="tip-text">两个区域紧邻布置，Coser同时可帮盲盒区引流，形成"找Coser合影 → 发圈 → 抽盲盒"的自然动线。</span>
    </div>
  </div>
</div>

<!-- Coser安排 -->
<div class="section">
  <div class="section-title"><span class="st-icon">🧝</span> Coser安排 · 2名</div>
  <div class="section-body">
    <p style="font-size:13px;color:var(--text-light);line-height:1.7;margin-bottom:10px;">
      邀请2名Coser扮演王者荣耀热门英雄，全程在展位B区引导引流、合影打卡。双人阵容更具吸引力，可互相配合拍照。
    </p>
    <div class="info-row">
      <div class="info-label">工作</div>
      <div class="info-value">手持品牌手持牌引流，与观众免费合影，引导发小红书/抖音带话题</div>
    </div>
    <div class="info-row">
      <div class="info-label">时间</div>
      <div class="info-value">8月2日 13:00-20:00（提前1.5小时到场化妆）</div>
    </div>
    <div class="info-row" style="border-bottom:none;">
      <div class="info-label">预算</div>
      <div class="info-value"><strong style="color:var(--brand);">2,500元</strong> 2名Coser</div>
    </div>

    <div class="sub-title" style="margin-top:14px;">🏆 推荐英雄·皮肤</div>
    <p style="font-size:12px;color:var(--text-light);margin-bottom:8px;">两名Coser建议选择不同风格的皮肤，一人选首选，一人选次选，形成差异搭配。</p>
    <div class="coser-cards">
      <div class="coser-card">
        <div class="cc-rank r1">1</div>
        <div class="cc-info">
          <div class="cc-name">大乔 · 白鹤梁神女</div>
          <div class="cc-reason">白+墨绿配色，国风鱼鳞纹路，与抹茶绿品牌色调一致，拍照出片</div>
        </div>
      </div>
      <div class="coser-card">
        <div class="cc-rank r2">2</div>
        <div class="cc-info">
          <div class="cc-name">貂蝉 · 遇见胡旋</div>
          <div class="cc-reason">敦煌绿+金配色，华丽度高，路人辨识度强</div>
        </div>
      </div>
      <div class="coser-card">
        <div class="cc-rank r3">3</div>
        <div class="cc-info">
          <div class="cc-name">西施 · 游龙清影</div>
          <div class="cc-reason">清雅国风，绿色系为主，服装成本低</div>
        </div>
      </div>
      <div class="coser-card">
        <div class="cc-rank r4">4</div>
        <div class="cc-info">
          <div class="cc-name">瑶 · 时之祈愿</div>
          <div class="cc-reason">年轻玩家接受度高，互动感好</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- 盲盒装置 -->
<div class="section">
  <div class="section-title"><span class="st-icon">🎁</span> 盲盒装置 · 拍照发圈即可抽奖</div>
  <div class="section-body">
    <div class="info-row">
      <div class="info-label">参与条件</div>
      <div class="info-value">与Coser合影并发小红书/抖音，带话题 <strong>#峡谷解腻挑战赛# #抹山集#</strong></div>
    </div>
    <div class="info-row" style="border-bottom:none;">
      <div class="info-label">核销</div>
      <div class="info-value">出示已发内容页面 → 抽取盲盒（每人限1次）</div>
    </div>
    <div class="sub-title" style="margin-top:12px;">🎰 奖品明细</div>
    <div class="prize-chips">
      <span class="prize-chip"><span class="pc-icon">☕</span> 买一送一 ×15</span>
      <span class="prize-chip"><span class="pc-icon">🔖</span> 8折券 ×5</span>
      <span class="prize-chip"><span class="pc-icon">🎉</span> 免单券 ×5</span>
      <span class="prize-chip"><span class="pc-icon">🍪</span> 小糕点/土豆片 ×20</span>
      <span class="prize-chip" style="background:#fef3c7;border-color:#fde68a;">共45份 · 100%中奖</span>
    </div>
  </div>
</div>

<!-- 预热推广 -->
<div class="section">
  <div class="section-title"><span class="st-icon">📱</span> 预热推广 · 提前5天</div>
  <div class="section-body">
    <p style="font-size:13px;color:var(--text-light);margin-bottom:8px;">
      7月27日拍摄、7月28日发布短视频，抖音+小红书同步投放。
    </p>
    <div class="info-row" style="border-bottom:none;">
      <div class="info-label">内容</div>
      <div class="info-value">Coser出镜亮相，展示盲盒装置和奖品，口播"8月2日万达广场王者荣耀比赛，现场有抹山集盲盒装置，100%中奖！还可以和Coser合影～"</div>
    </div>
    <div class="timeline" style="margin-top:12px;">
      <div class="tl-item">
        <div class="tl-date">7月27日</div>
        <div class="tl-text">提前拍摄</div>
        <div class="tl-sub">Coser出镜 + 盲盒展示 + 口播</div>
      </div>
      <div class="tl-item">
        <div class="tl-date">7月28日</div>
        <div class="tl-text">短视频发布</div>
        <div class="tl-sub">抖音 + 小红书双平台</div>
      </div>
      <div class="tl-item">
        <div class="tl-date">8月2日</div>
        <div class="tl-text">活动当天</div>
        <div class="tl-sub">Coser引导 + 盲盒运营</div>
      </div>
    </div>
  </div>
</div>

<!-- 人员配置 -->
<div class="section">
  <div class="section-title"><span class="st-icon">👥</span> 人员配置 · 4人</div>
  <div class="section-body">
    <table class="price-tbl">
      <thead><tr><th>岗位</th><th>人数</th><th>职责</th></tr></thead>
      <tbody>
        <tr><td><strong>Coser</strong></td><td>2人</td><td>引导引流、合影打卡、现场氛围</td></tr>
        <tr><td><strong>盲盒核销员</strong></td><td>1人</td><td>核验发圈记录、发放盲盒、登记奖品</td></tr>
        <tr><td><strong>机动/摄影</strong></td><td>1人</td><td>现场拍照、物料看管、支援各岗位</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- 物料清单 -->
<div class="section">
  <div class="section-title"><span class="st-icon">📦</span> 物料清单</div>
  <div class="section-body">
    <table class="price-tbl">
      <thead><tr><th>物料</th><th>数量</th><th>备注</th></tr></thead>
      <tbody>
        <tr><td>盲盒装置</td><td>1套</td><td>现有装置，直接搬运</td></tr>
        <tr><td>展位背景板</td><td>1块</td><td>抹茶绿主色+Logo</td></tr>
        <tr><td>打卡背景墙</td><td>1面</td><td>"峡谷解腻站"主题</td></tr>
        <tr><td>Coser手持牌</td><td>4块</td><td>英雄台词+Slogan，2名Coser各2块</td></tr>
        <tr><td>补光灯</td><td>1台</td><td>保证出片效果</td></tr>
        <tr><td>主办方饮品</td><td>100杯</td><td>品牌提供给主办方作为赞助</td></tr>
        <tr><td>盲盒奖券/奖品</td><td>45份</td><td>买一送一15+8折券5+免单券5+糕点土豆片20</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- 预算 -->
<div class="section">
  <div class="section-title"><span class="st-icon">💰</span> 预算明细</div>
  <div class="section-body">
    <div class="budget-item">
      <span class="bi-label">Coser邀请<span class="bi-note">2名×1天，含妆造</span></span>
      <span class="bi-price">2,500元</span>
    </div>
    <div class="budget-item">
      <span class="bi-label">主办方饮品<span class="bi-note">100杯</span></span>
      <span class="bi-price">700元</span>
    </div>
    <div class="budget-item">
      <span class="bi-label">盲盒奖券<span class="bi-note">买一送一×15 + 8折券×5 + 免单券×5 + 糕点土豆片×20</span></span>
      <span class="bi-price">270元</span>
    </div>
    <div class="budget-item">
      <span class="bi-label">备用金</span>
      <span class="bi-price">600元</span>
    </div>
    <div class="budget-item total">
      <span class="bi-label">合计</span>
      <span class="bi-price">约4,070元</span>
    </div>
  </div>
</div>

</div>
</body>
</html>
