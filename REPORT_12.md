# 第12回 Webエンジニアリング演習 レポート
## 学籍番号
4724124
## Promiseとawaitの役割
Promiseは関数の実行結果を受け取り、awaitはPromiseが結果を受け取るまで関数の続きを停止して結果を待てる。
## 4状態と表示ファイルの対応
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/96cc9027-f49a-40a3-8091-6015cf71fcd7" />
export default function Loading() {
    return <main><h1>TODO</h1><p>TODOを読み込み中...</p></main>;
}
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/50d0fe34-1a7a-4212-bfb4-744245121189" />
import "server-only";
import type { Todo } from "@/lib/types";

const todos: Todo[] = [
    { id: 1, title: "Next.jsを学ぶ", completed: true },
    { id: 2, title: "実行場所を分ける", completed: false },
];

export async function getTodos(): Promise<Todo[]> {
    await new Promise<void>((resolve) => setTimeout(resolve, 1500));
    return todos;
}
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/c5f5ae58-5f95-4e6e-b7d9-51d36d8a5f72" />
import "server-only";
import type { Todo } from "@/lib/types";

const todos: Todo[] = [
    { id: 1, title: "Next.jsを学ぶ", completed: true },
    { id: 2, title: "実行場所を分ける", completed: false },
];

export async function getTodos(): Promise<Todo[]> {
    await new Promise<void>((resolve) => setTimeout(resolve, 1500));
    return[];
}
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/8f2e0e8d-705c-4df7-b036-50cda6748661" />
import "server-only";
import type { Todo } from "@/lib/types";

const todos: Todo[] = [
    { id: 1, title: "Next.jsを学ぶ", completed: true },
    { id: 2, title: "実行場所を分ける", completed: false },
];

export async function getTodos(): Promise<Todo[]> {
    await new Promise<void>((resolve) => setTimeout(resolve, 1500));
    throw new Error("取得に失敗しました。");
}



## 0件表示の実装と確認
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/484d2b91-2a3b-4a2b-90ae-4efbe70448da" />
import "server-only";
import type { Todo } from "@/lib/types";

const todos: Todo[] = [
    { id: 1, title: "Next.jsを学ぶ", completed: true },
    { id: 2, title: "実行場所を分ける", completed: false },
];

export async function getTodos(): Promise<Todo[]> {
    await new Promise<void>((resolve) => setTimeout(resolve, 1500));
    return [];
}

