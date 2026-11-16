# 第8回 Webエンジニアリング演習 レポート
## 学籍番号
4724124
## コンポーネント構成
src/
├── App.tsx
├── data.ts
├── types.ts
└── components/
├── TodoItem.tsx
└── TodoList.tsx
## `TodoItem`のProps型
export const todos: Todo[] = [
    { id: 1, title: "Reactを学ぶ", completed: true, dueDate: "2026-8-23"},
    { id: 2, title: "Propsを確認する", completed: false, dueDate: "2026-12-7"},
    { id: 3, title: "Stateを更新する", completed: false },
];
## 期限あり・なしの画面確認結果
export function TodoItem({ todo }: TodoItemProps) {

    if(todo.dueDate){
        const now = new Date();
        const year = String(now.getFullYear());
        const month = String(now.getMonth());
        const day = String(now.getDay());
        const date = `${year}-${month}-${day}`;
        const result = date.split("-");
        const todo_result = todo.dueDate.split("-");
        var Fontcolor = "";

        if (Number(result[0]) > Number(todo_result[0]) || Number(result[1]) > Number(todo_result[1]) || Number(result[2]) > Number(todo_result[2])) {
            Fontcolor = "red";
        }else{
            Fontcolor = "black";
        }
    }
    

    return (
        <li>
            <strong>{todo.title}</strong>
            <span> {todo.completed ? "(完了)": "(未完了)"}</span>
            {todo.dueDate && <span style={{ color: Fontcolor }}>期限: {todo.dueDate}</span>}
        </li>
    );
}
