# 設計メモ

PostgreSQLのshared_bufferの有無チェック
-> BufTableLookup()で可能。BufferAlloc()を参照。共有ロック獲得用の関数もextensionから呼び出し可能。

Linuxのpage cacheの有無チェック
-> find_get_page()で可能。do_generic_file_read()などが良いリファレンス。

NVMeドライバは /dev/nvme0n1p1 などのデバイスファイルを持ち、こいつに対して ioctl(2) を行う。
-> 対象のファイル自体ではない事に留意。

したがって、P2P DMAの対象ファイルとは別。
file descriptorをfget()関数に渡せばfile構造体をgetできる。最後にfputしてあげないとダメ。

## ファイルオフセット->セクタ番号への変換

VFSでI/Fが規定されているわけではない。
EXT4: ext4_get_block
XFS:  xfs_get_blocks
のような関数コールが必要。これら関数はEXPORT_SYMBOL()されていないので、自前で関数ポインタをlookupしないとダメ。さらに、モジュールがunloadされたらシンボル:アドレスのペアをinvalidateする必要がある。
register_module_notifier()で登録可能。

DMなどが挟まっているケースでは、さらに物理ブロック位置を解決できるようにしないとダメ。
DBではRAIDほぼ必須なので、商用ライセンス版の独自機能にするか？
RAIDの場合、同じファイルを複数のデバイスが構成する。->全てNVMeデバイスでないとダメというのは制約条件になるだろう。

TODO: ext4_get_block()で返されるblock_deviceは何を指すのか？たぶんDMデバイス。
      物理的にNVMEなら何の問題もない。

## メインメモリ->GPU RAMへのDMA

いったんホストメモリにマップされた後という前提。
dmaengineを使うasync_memcpyという実装があるので、これを使えないかどうか確認。
DMA元がshared_bufferの場合、get_user_pagesしないとダメなはず。（コピーは不要？）
page cacheならそのまま使えてほしい。

## 雑多なメモ

NVMe区画上に作ったファイルの filp->f_inode->i_sb を手繰ってみると、nvmeデバイス
(major=254)ではなく、blkext(major=259)として見えている。
おそらく、こいつがNVMeデバイスをブロックデバイスに見せている。
block/genhd.c にて定義されている。BLOCK_EXT_MAJOR == 259 なのでチェックは容易。

i_sb->bd_disk を参照した結果
  major = 259
  first_minor = 0
  minors = 0
  disk_name = nvme0n1
  fops = nvme_fops

=> これを使って NVME デバイスのioctl()をコールできるはず。

## DMデバイスの場合

調べ中…。
