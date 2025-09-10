# 
この端末で ~/catkin_ws に入っているパッケージを使えるようにする


# Rviz & gazebo

- Rviz: シミュレータではない。可視化用。
- gazebo: シミュレータ

# DYNAMIXEL

## U2D2

- **概要**
    
    PCのUSBポートとDYNAMIXEL（サーボ）間の**通信インターフェース**として機能する小型モジュール
    
- **特徴**
    - 幅広い対応：3ピン（TTL）、4ピン（RS‑485）、4ピン（UART）の通信に対応。AX/MXシリーズ、Xシリーズ、Pシリーズ、Proシリーズなど多数のモデルを接続可能
    - 高速通信：最大6 Mbpsまでの高ボーレートに対応
    
    <aside>
    💡
    
    ボーレート（Baud Rate）は、シリアル通信における1秒あたりのデータ転送速度を表す単位です。通信インターフェースにおいて、このケースではU2D2がDYNAMIXELサーボとの通信で最大6 Mbps（6メガビット/秒）の高いボーレートに対応していることを示しています。
    
    </aside>
    
    - 組立実用性：マウント用ホール付きで、ロボットへの取り付けが容易
    - 電源供給なし：通信のみ担当するため、サーボには**別途電源供給が必要**（外部電源またはPower Hubと併用）。
- **使い方**
    1. U2D2をUSBでPC接続
    2. TTL／RS‑485ケーブルでDYNAMIXELへ接続
    3. 電源（電池またはSMPSなど）をサーボに供給
    4. Robotis公式ソフト（Dynamixel Wizard 2.0、SDK、ROSなど）で制御

[[DYNAMIXELの各モードをROS 2で動かす](https://zenn.dev/tasada038/articles/422d3f7f2232bb)](https://zenn.dev/tasada038/articles/422d3f7f2232bb)

[[Dynamixelモータ(Protocol2.0)のセットアップ - Qiita](https://qiita.com/HappyTatsuhito/items/6d9ea95fc41b76d58c8e)](https://qiita.com/HappyTatsuhito/items/6d9ea95fc41b76d58c8e)

## DXSharingBoard

- **概要**
    
    DYNAMIXEL Xシリーズ用の**電源／信号分配基板**。複数のXシリーズサーボを一括で接続＆電源供給でき、ACアダプタ等を流用しやすくする設計。
    
- **用途**
    - JST EHコネクタを複数搭載しており、Xシリーズの通信と電源ラインを効率的に分配。
    
    <aside>
    💡
    
    JST EHコネクタは、日本製端子（Japan Solderless Terminal）社が製造する電子機器用の接続コンポーネントで、DYNAMIXELのXシリーズサーボモーターとの通信および電源供給に使用されます。DXSharingBoardに複数搭載されており、サーボモーターの電源ラインと通信ラインを効率的に分配する役割を担っています。
    
    </aside>
    
    <aside>
    💡
    
    Xシリーズは、ROBOTIS社が製造するDYNAMIXELブランドのサーボモーターシリーズの一つです。JST EHコネクタを使用して通信と電源供給を行い、DXSharingBoardなどの専用基板と組み合わせて複数のサーボを効率的に制御できるのが特徴です。
    
    </aside>
    
    - 市販のACアダプタを使用可能。ただし、実際の消費電力が高い構成では、アダプタ容量が不足する場合あり
- **メリット**
    - ケーブル配線が整理しやすくなる。
    - 複数サーボの給電・データをまとめて扱えるため、プロトタイプや制御システムの配線管理が簡易化。

# WSL (Windows Subsystem for Linux)

[[WSL2からVSCodeが起動しない場合の対処方法　（Command ‘code’ not found, but can be installed with: sudo snap install code） | Snow System](https://snowsystem.net/other/windows/vscode-wsl-run-error/)](https://snowsystem.net/other/windows/vscode-wsl-run-error/)