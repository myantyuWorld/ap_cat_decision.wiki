Welcome to the ap_cat_decision wiki!

# 設計

- [ ] [1]ラズパイ環境構築
- [ ] [2]動体検出プログラム作成 https://qiita.com/seri28/items/3ae4a2c87e352e976b46
- [ ] [3]検出したら、写真撮影し、API叩く（YOLOマシン）
- [ ] [4]ローカルに保存する（ラズパイの
- [ ] [5]写真使って、分析かける（その際の過程などは記録化[google colabにて]
- [ ] [6]YOLOマシン環境構築
- [ ] [7]APIキックしたら、YOLO分析し、Teamsに通知するPGを開発(yoloのdetect.py)をちょいといじればできそう
- [ ] [8]TBD

---

No.5については、収集した写真を使って、モデルを構築する作業、ラベリングする工数にする
-[※ ラベリングについてはこちら](https://github.com/tzutalin/labelImg)

| No | 工数(h) | 
| - | - |
| 1 | 1 | 1 |
| 2 | 5.0 | 8.0 |
| 3 | 2 | 5.0 |
| 4 | 1 | 2.5 |
| 5 | 2.5 | 2.5 | 
| 6 | 1 | 2.5 | 
| 7 | 5 | 8.0 | 

・ min, maxで出して、その平均で出してみる  
・ 確度が低いものをマージンとって、再度見積もりする（但し、確度の低いタスクは、事前検証・調査して対応する）  

---

## cf.
- [markdown table generator](https://notepm.jp/markdown-table-tool)