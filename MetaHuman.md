# MetaHumap のセットアップ

### 1. [こちらのプロジェクト](https://github.com/HAL9HARUKU/MopUE4/wiki/Setup)を用意します。

### 2. Quixel Bridge から MetaHuman を Export します。

![001](https://user-images.githubusercontent.com/33665775/118388554-3b1ffd80-b660-11eb-8add-75c2b502ad1f.jpg)
![002](https://user-images.githubusercontent.com/33665775/118388555-3ce9c100-b660-11eb-91ef-124d441dc699.jpg)

### 3. UE4 プロジェクトで Enable Missing を押し UE4 を再起動します。

![003](https://user-images.githubusercontent.com/33665775/118388556-3d825780-b660-11eb-9576-e7433e04d20b.jpg)
![004](https://user-images.githubusercontent.com/33665775/118388557-3e1aee00-b660-11eb-8974-da1e58abb536.jpg)

### 4. Mop Content の Maps > MopSampleMap を開きます。

![005](https://user-images.githubusercontent.com/33665775/118388558-3e1aee00-b660-11eb-8a92-08a5acee2734.jpg)

### 5. Content の MetaHuman フォルダーにあるインポートした MetaHuman の Blueprint を開き、親クラスを MP_MopPawn に変更します。

![020](https://user-images.githubusercontent.com/33665775/118388574-43783880-b660-11eb-9dee-7314fa1a0f33.jpg)
![021](https://user-images.githubusercontent.com/33665775/118388575-4410cf00-b660-11eb-8379-5a374f1711f3.jpg)

### 6. Body の Animation Mode を Use Animation Blueprint にし、Anim Class を CR_MetaHuman_RotationOnly に置き換えます。

![007](https://user-images.githubusercontent.com/33665775/118388560-3eb38480-b660-11eb-9675-5f8c39a04bab.jpg)
![022](https://user-images.githubusercontent.com/33665775/118388576-4410cf00-b660-11eb-835a-b90c82c5c570.jpg)

### 7. VMC to Mop(https://github.com/HAL9HARUKU/VMCtoMOP) と VMC Protocol Performer アプリケーションを使いモーションデータを送信します。

![023](https://user-images.githubusercontent.com/33665775/118388577-44a96580-b660-11eb-97c6-ba3fb521010b.jpg)
