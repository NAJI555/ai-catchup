# ai-catchup GitHub Pages 配信台帳

公開先: `https://naji555.github.io/ai-catchup/`

このリポジトリは GitHub Pages の公開専用経路です。検索エンジン向けには、ルートの `robots.txt` で全パスを拒否し、各公開 HTML の `<head>` に `noindex,nofollow,noarchive` を指定します。これは検索抑制であり、URLを知る人へのアクセス制御ではありません。

## 公開物

| ファイル | 用途 | 公開日 | 元データ |
| --- | --- | --- | --- |
| `index.html` | AI進化キャッチアップ | 週次更新 | `NJ_Life_with_AI/scripts/ai/ai_catchup/web/index.html` |
| `setup.html` | 会社 PC へ指示書を届ける道（いまは空・必要な時に中身を置く） | 2026-05-25 | 履歴管理のみ |
| `nas-mem32-verify-3b7e1c.html` | NAS（DXP4800 GT）のメモリ 32GB：「3200 の品を 2400〜2666 で使う」の裏取りの結果と BIOS の設定で試す計画（NJ 向けの絵と札・原文は畳む） | 2026-10-19 | `NJ_Life_with_AI/projects/AI環境/PC1_vLLM互換Qwen環境/nas/32GBメモリ_裏取りと計画.html` |
| `9950962a7eecc4da/index.html` | N-VAN e: の OBD を自作で読んだ記録（同僚向け・NAS の wattchecker にも同じ中身） | 2026-10-14 | `NJ_Life_with_AI/projects/IoT/wattchecker/同僚向け/N-VANeのOBDを自作で読んだ記録.html` |

## NAS へ移した物（2026-11-11・台帳 D-184）

NAS が動いている時に見る頁は NAS（`http://100.127.224.100:8080/apps/`）へ移し、元の住所は「NAS へ移した」の 1 行の頁にした（自動の転送はしない）。対象＝`diy-stair-*`（5）・`nvan-bed-viewer-a4e86d.html`・`jugai-ref-841006.html`・`nas-dashboard-76f9ad.html`・`nas-migration-plan-8f3a1d.html`。`task14-nlm-500.html` は外した（git の履歴に残る）。`fn-gummy-check-707311.html` は 2026-08-15 に外し済み（NAS の家族 Web 版が正本）。GitHub に残すのは、NAS が止まる間に要る頁（メモリ試験）と、NAS に届かない所（同僚・会社の PC）で読む頁だけ。正本の台帳＝`NJ_Life_with_AI/projects/IoT/network/NAS移行/頁の入口/頁の台帳.json`。

## noindex確認

```powershell
Invoke-WebRequest https://naji555.github.io/ai-catchup/robots.txt | Select-Object -ExpandProperty Content
(Invoke-WebRequest https://naji555.github.io/ai-catchup/nas-mem32-verify-3b7e1c.html).Content | Select-String 'noindex,nofollow,noarchive'
```

## rollback

公開commitを取り消す場合は、履歴を残してrevertします。

```powershell
git revert <公開commitのSHA>
git push origin main
```
