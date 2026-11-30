# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724124
## URLとファイルの対応
/aboutでaboutフォルダのpage.tsxが表示され、/todosだったらtodosフォルダのpage.tsxが表示されました。
Linkタグの移動も問題ありませんでした。
## layoutとchildrenの役割
layoutは各URLの外枠を作ります。childrenは各pageの表示を受け取り、layoutが表示を受け取ったchildrenを受け取り、外枠の中の中身を生成する。
## 3ページの動作確認
export default function TodosPage() {
    return (
        <main>
            <h1>TODO</h1>
            <p>TODO一覧のためのページである。</p>
        </main>
    );
}
 GET / 200 in 76ms (next.js: 25ms, application-code: 51ms)
 GET /about 200 in 38ms (next.js: 14ms, application-code: 24ms)
 GET /todos 200 in 447ms (next.js: 375ms, application-code: 72ms)
