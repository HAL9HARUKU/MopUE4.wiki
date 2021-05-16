# Mqnnequin のセットアップ

### 1. UE4.26 で新規プロジェクトを作成します。

![2021-05-16 01-14-35 mp4_snapshot_00 01 078](https://user-images.githubusercontent.com/33665775/118382185-d64baf80-b62d-11eb-8b28-581a84ff9628.jpg)

### 2. Plugins から OSC と Control Rig を有効にし UE4 プロジェクトを閉じます。

![2021-05-16 01-14-35 mp4_snapshot_00 03 558](https://user-images.githubusercontent.com/33665775/118382186-d77cdc80-b62d-11eb-8d9b-4c29edb8a42c.jpg)
![2021-05-16 01-14-35 mp4_snapshot_00 07 627](https://user-images.githubusercontent.com/33665775/118382187-d77cdc80-b62d-11eb-9e69-238d0f3c5bd1.jpg)
![2021-05-16 01-14-35 mp4_snapshot_00 13 778](https://user-images.githubusercontent.com/33665775/118382188-d8157300-b62d-11eb-9725-7f298021df4a.jpg)
![2021-05-16 01-14-35 mp4_snapshot_00 16 775](https://user-images.githubusercontent.com/33665775/118382189-d8157300-b62d-11eb-9812-7a3f794e5490.jpg)

### 3. UE4 のテンプレートプロジェクト(C:\Program Files\Epic Games\UE_4.26\Templates\TemplateResources\Standard)などから Mannequin フォルダーを入手し Content にコピーします。

![2021-05-16 01-14-35 mp4_snapshot_00 46 517](https://user-images.githubusercontent.com/33665775/118382191-d946a000-b62d-11eb-931d-e98e3a67b83a.jpg)
![2021-05-16 10-32-52 mp4_snapshot_00 00 512](https://user-images.githubusercontent.com/33665775/118382639-71468880-b632-11eb-9f1b-eb012b23f805.jpg)
![2021-05-16 01-14-35 mp4_snapshot_00 49 851](https://user-images.githubusercontent.com/33665775/118382705-e9ad4980-b632-11eb-87ec-b176c6325e1b.jpg)

### 4. Plugins/Mop フォルダーを UE4 プロジェクトフォルダーにコピーします。

![2021-05-16 01-14-35 mp4_snapshot_02 04 540](https://user-images.githubusercontent.com/33665775/118382198-dba8fa00-b62d-11eb-95f4-465a99699ad6.jpg)

### 5. UE4 プロジェクトを開き SK_Mannequin のスケルトンを修正します。

![2021-05-16 01-14-35 mp4_snapshot_01 17 521](https://user-images.githubusercontent.com/33665775/118382193-d9df3680-b62d-11eb-9f27-089d75f7d64c.jpg)
![2021-05-16 01-14-35 mp4_snapshot_01 20 119](https://user-images.githubusercontent.com/33665775/118382194-d9df3680-b62d-11eb-856c-6354eb0c06ee.jpg)
![2021-05-16 01-14-35 mp4_snapshot_01 22 819](https://user-images.githubusercontent.com/33665775/118382195-da77cd00-b62d-11eb-9d05-d656634e7268.jpg)
![2021-05-16 01-14-35 mp4_snapshot_01 23 533](https://user-images.githubusercontent.com/33665775/118382196-da77cd00-b62d-11eb-9bca-bffd42ea78eb.jpg)

### 6. BP_MopPawn を親クラスとして BP_Mannequin ブループリントを作成します。

![2021-05-16 01-14-35 mp4_snapshot_01 43 123](https://user-images.githubusercontent.com/33665775/118382197-db106380-b62d-11eb-983a-290b1132dd4e.jpg)
![2021-05-16 01-14-35 mp4_snapshot_02 27 648](https://user-images.githubusercontent.com/33665775/118382199-dba8fa00-b62d-11eb-943c-e9fc223891f5.jpg)
![2021-05-16 01-14-35 mp4_snapshot_02 29 028](https://user-images.githubusercontent.com/33665775/118382200-dc419080-b62d-11eb-9bc8-a80254d15ca1.jpg)

### 7. Skeletal Mesh コンポーネントを追加し Mesh に SK_Mannequin を登録します。

![2021-05-16 01-14-35 mp4_snapshot_02 43 665](https://user-images.githubusercontent.com/33665775/118382201-dc419080-b62d-11eb-8ac8-76756062d77f.jpg)
![2021-05-16 01-14-35 mp4_snapshot_02 47 639](https://user-images.githubusercontent.com/33665775/118382202-dcda2700-b62d-11eb-91d2-dc68804d25b9.jpg)

### 8. Animation クラスに ABP_Mannequin_RotationOnly を登録しコンパイル後、保存します。

![2021-05-16 01-14-35 mp4_snapshot_02 52 133](https://user-images.githubusercontent.com/33665775/118382203-dcda2700-b62d-11eb-8051-8cc734060136.jpg)

### 9. Mop Content > Maps > MopSampleMap を開きます。

![2021-05-16 01-14-35 mp4_snapshot_03 11 073](https://user-images.githubusercontent.com/33665775/118382204-dd72bd80-b62d-11eb-9f7a-deb1918ac085.jpg)

### 10. BP_Mannequin を Viewport にドラッグ＆ドロップし、BP_Mannequin の Mop > MopReceiver に Map 上にある BP_MopReceiver を指定します。

![2021-05-16 01-14-35 mp4_snapshot_03 36 675](https://user-images.githubusercontent.com/33665775/118382205-de0b5400-b62d-11eb-8101-5b1faf788594.jpg)
![2021-05-16 01-14-35 mp4_snapshot_03 38 001](https://user-images.githubusercontent.com/33665775/118382206-de0b5400-b62d-11eb-93e7-11704e506d09.jpg)

### 11. BP_MopReceiver の Mop > Port を確認します。

![2021-05-16 01-14-35 mp4_snapshot_03 40 180](https://user-images.githubusercontent.com/33665775/118382207-dea3ea80-b62d-11eb-97d6-07c9623fa7cd.jpg)

### 12. VMC to Mop(https://github.com/HAL9HARUKU/VMCtoMOP) と VMC Protocol Performer アプリケーションを使いモーションデータを送信します。

![2021-05-16 01-14-35 mp4_snapshot_04 11 595](https://user-images.githubusercontent.com/33665775/118382208-dea3ea80-b62d-11eb-81dd-45c3af9ef365.jpg)

# 備考
- モーションデータは「Root姿勢」と「Bone回転」のみ利用しています。
