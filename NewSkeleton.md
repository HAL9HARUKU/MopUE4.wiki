# 新しいスケルトンのセットアップ

### 1. [こちらのプロジェクト](https://github.com/HAL9HARUKU/MopUE4/wiki/Setup)を用意します。

### 2. Mop Content の Maps > MopSampleMap を開きます。

![005](https://user-images.githubusercontent.com/33665775/118388558-3e1aee00-b660-11eb-8a92-08a5acee2734.jpg)

### 3. 新しいスケルトンを右クリックし Create Control Rig で Control Rig を生成します。

![013](https://user-images.githubusercontent.com/33665775/118388566-4115de80-b660-11eb-865d-50598107de91.jpg)
![014](https://user-images.githubusercontent.com/33665775/118388567-4115de80-b660-11eb-88af-ad4084da3fcf.jpg)

### 4. CR_Mannequin_RotationOnly と新しく生成された Control Rig を開きます。

### 5. My Blueprint の変数をコピーし、各ボーン名に新しいスケルトンのボーン名を指定します。

![017](https://user-images.githubusercontent.com/33665775/118388976-73284000-b662-11eb-8cba-b294779fbe61.jpg)

### 6. Rig Hierarchy の各コントロールをコピーします。

![018](https://user-images.githubusercontent.com/33665775/118388572-42470b80-b660-11eb-8634-035180ed9672.jpg)

### 7. 新しい Control Rig の Rig Graph のノードをすべて削除し、CR_Mannequin_RotationOnly の Rig Graph からコピーします。

![024](https://user-images.githubusercontent.com/33665775/118388578-4541fc00-b660-11eb-82d3-b86f215735e5.jpg)

### 8. キャラクターが T ポーズになるようにパラメーターを調整します。

![019](https://user-images.githubusercontent.com/33665775/118388573-42dfa200-b660-11eb-8570-20fea2ac3b01.jpg)

### 9. Mop Content > Blueprints にある ABP_Mannequin_Rotator をコピーし、新しく生成された Animation Blueprint を右クリックし Retarget Anim Blueprints > Duplicate Anim Blueprints and Retarget で新しいスケルトンにリターゲットします。

![008](https://user-images.githubusercontent.com/33665775/118388561-3f4c1b00-b660-11eb-9eef-90f86485818e.jpg)
![009](https://user-images.githubusercontent.com/33665775/118388562-3f4c1b00-b660-11eb-96ad-16444d5615a4.jpg)
![010](https://user-images.githubusercontent.com/33665775/118388563-3fe4b180-b660-11eb-8ccc-8d4eb0c63353.jpg)
![011](https://user-images.githubusercontent.com/33665775/118388564-407d4800-b660-11eb-90f8-b60f6776d211.jpg)
![012](https://user-images.githubusercontent.com/33665775/118388565-407d4800-b660-11eb-805a-debc4d4eef72.jpg)

### 10. 新しく生成された Animation Blueprint の AnimGraph を開き Control Rig の Control Rig Class を新しく生成された Control Rig に置き換えます。

![015](https://user-images.githubusercontent.com/33665775/118388568-41ae7500-b660-11eb-9600-d534b9c80f0c.jpg)
![016](https://user-images.githubusercontent.com/33665775/118388569-41ae7500-b660-11eb-98a2-19fad6710f59.jpg)

### 11. BP_MopPawn を親クラスとして BP_Mannequin ブループリントを作成します。

[参考1](https://github.com/HAL9HARUKU/MopUE4/wiki/Setup#6-bp_moppawn-%E3%82%92%E8%A6%AA%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%A8%E3%81%97%E3%81%A6-bp_mannequin-%E3%83%96%E3%83%AB%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%BE%E3%81%99)

[参考2](https://github.com/HAL9HARUKU/MopUE4/wiki/Setup#7-skeletal-mesh-%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97-mesh-%E3%81%AB-sk_mannequin-%E3%82%92%E7%99%BB%E9%8C%B2%E3%81%97%E3%81%BE%E3%81%99)

[参考3](https://github.com/HAL9HARUKU/MopUE4/wiki/Setup#8-animation-%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AB-abp_mannequin_rotationonly-%E3%82%92%E7%99%BB%E9%8C%B2%E3%81%97%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E5%BE%8C%E4%BF%9D%E5%AD%98%E3%81%97%E3%81%BE%E3%81%99)

### 12. VMC to Mop(https://github.com/HAL9HARUKU/VMCtoMOP) と VMC Protocol Performer アプリケーションを使いモーションデータを送信します。

![023](https://user-images.githubusercontent.com/33665775/118388577-44a96580-b660-11eb-97c6-ba3fb521010b.jpg)
