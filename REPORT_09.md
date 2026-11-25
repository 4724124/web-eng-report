# 第9回 Webエンジニアリング
## 学籍番号
4724124
## Stateの一覧と 役割
titleはTodoの文字列、todoはTodo配列を持つ
## 完了ボタンから画面更新まで
function handleSubmit(event: SubmitEvent<HTMLFormElement>){
    event.preventDefault();
    const normalizedTitle: string = title.trim();
    if (normalizedTitle === ""){
      return;
    }
    const newTodo: Todo = {
      id: Date.now(), title: normalizedTitle, completed: false,
    };
    setTodos((current) => [...current, newTodo]);
    setTitle("");
  }
Stateの持ち主はApp
Propsとの関係は親が覚えた値を、子へ渡して表示する
## 空白入力を 防ぐコードと確認結果
function handleSubmit(event: SubmitEvent<HTMLFormElement>){
    event.preventDefault();
    const normalizedTitle: string = title.trim();
    if (normalizedTitle === ""){
      return;
    }
    const newTodo: Todo = {
      id: Date.now(), title: normalizedTitle, completed: false,
    };
