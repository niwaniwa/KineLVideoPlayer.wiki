## 階層構造

 Kinel
 > VideoPlayer
 > >
 > > KinelVideoPlayer.prefab
 > >
 > > Prefab
 > > > 2.0.0
 > > > > Prototype　(開発中のぷれふぁぶ等)
 > > > >
 > > > > UIComponents (UI様のプレハヌ)
 > > > >
 > > > > KineLVP Playlist.prefab (プレイリストプレハブ)
 > > > >
 > > > > KineLVP Playlist(tab).prefab (プレイリストグループプレハブ)
 > > > >
 > > > > KineLVP QueuePlaylist.prefab (プレイリストプレハブ)
 > > > >
 > > > > KineLVP Screen.prefab (スクリーンプレハブ)
 > > > >
 > > > > KineLVP UI Main.prefab (UIプレハブ)
 > > > >
 > > > > KineLVP Screen Debug.prefab (スクリーン用プレハブ)
 > > > >
 > > > > KineLVP Video History.prefab (プレイリストプレハブ)
 > > > >
> > > > > Internal (内部システム用)
> > > > >
> > > > > > KVP System (ビデオプレイヤーのコアシステム部分)
> > > > > > 
> > > > > > KVP MainUI proto 2021 (試作したUI)

## Prefab説明
各PrefabはInternal内の```KVP System.prefab```に依存します。このPrefabが一つの場合は自動的に設定されますが、複数のプレイヤーが存在する場合は自身で設定する必要があります。
### - KineLVP Playlist
プレイリストPrefab。旧バージョンのプレイリストの代替です。詳しくは「プレイリストについて」をお読みください。

### - KineLVP Playlist(tab)
複数プレイリストをまとめてあるPrefab。旧バージョンの煩雑な設定を改善しました。

### - KineLVP QueuePlaylist
プレイヤーがゲーム内でURLを入力して動画を追加できるリストを追加します。

### - KineLVP Video History
プレイヤーが対象の動画プレイヤーにて再生した動画を記録します。

### - KineLVP Screen Debug
Screen向けの設定を提供します。
- ミラー内で反転するか
- スクリーンを反転するか
- 透明度
- 黒さ
