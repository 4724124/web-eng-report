# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724124
## ServerとClientの分担図
サーバーは受け取ったデータで表示を組み立て、クライアントは入力を受け取ったり、ボタンの入力に反応したりする。
## Propsの型と境界を置いた理由
PropsはIDと完了状態を受け取って、一覧に必要な表示を組み立てて、境界を置いた理由は入力を受けたり、表示を組み立てるなどの動作を役割に応じて分けるため。
## 入力とクリックの確認
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/2c52adb5-d42b-4e9b-ba9b-3f4f2cf45802" />
"use client";

type ToggleButtonProps = {
    id: number;
    completed: boolean;
};

export function ToggleButton({ id,completed }: ToggleButtonProps) {

    const word = completed ? "未完了" : "完了";

    const handleClick = () => {
        console.log(id);
    }

    return (
        <button onClick={handleClick}>
            {word}
        </button>
    );
}
