1. 歌曲信息(cn/jp)存储字段(json)

   - `id`(int): 歌曲id，范围为0-9999。值来自于机台内部谱面id取int值（从右往左数）1-4位。

   - `title`(str): 歌曲名称。

   - `artist`(str): 歌曲作家。

   - `genre`(str): 歌曲所述机台流派。

   - `bpm`(str): 歌曲每分钟节拍数。

   - `image_url`(str): 歌曲封面图片地址。可从 https://maimaidx.jp/maimai-mobile/img/Music 在线读取。

   - `sheets`: 谱面组信息，包含 `sd`, `dx`, `utage` 三个属性，分别表示标准谱面组、DX谱面组、宴谱面组的信息。
   
     - 谱面组通用属性：
       - `version`(int): 日服更新版本。
       - `version_cn`(int): 国服更新版本。
       - `date`(int): 日服更新(复活)日期，为8位int。
       - `contents`: 该谱面组下各个谱面的具体信息。
         - `level_id`(int): 谱面id。当谱面组类型为 `sd`, `dx` 时，取值范围为0-4，分别代表 `BASIC`, `ADVANCED`, `EXPERT`, `MASTER`, `ReMASTER` 难度的谱面信息；当谱面组类型为 `utage` 时，该值的意义为机台内部id（从右往左数）第5位数字的值：例如对于内部id为`100199`的谱面组，这个值为`0(1[0]0199)`。
         - `level`(list[int]): 当谱面组类型为 `sd`, `dx` 时，表示从该谱面更新版本开始到日服最新版本的谱面定数列表，不包含旧框版本的定数，均从dx初代版本开始统计；当谱面组类型为 `utage` 时，为日服最新版本该谱面的定数所构成的**单数据列表**，该定数并不表示精确的内部定数，仅仅用于表示宴谱的标级(例如`12+?`)。
         - `designer`(str): 谱面设计者（名义）。
         - `notes`(list[int]): 谱面各类音符数量，共5种，按顺序分别表示了 `Tap`, `Hold`, `Slide`, `Touch`, `Break`音符的数量。
       - 当谱面组类型为 `utage` 时，`contents`拥有以下额外属性：
         - `kanji`(str): 该宴谱面的汉字标识。
         - `comment`(str): 该宴谱面的评论。
         - `is_buddy`(bool): 是否为双人(BUDDY)谱面。当该谱面为双人谱面时，`notes`统计的音符数量为左右谱面之和。
         - `notes_left`, `notes_right`(list[int]): 双人谱面左、右谱面的各类音符数量，类型说明同notes。
   
   - 一个例子（歌曲为`チルノのパーフェクトさんすう教室`）
   
     ```json
     {
       "id": 199,
       "title": "チルノのパーフェクトさんすう教室",
       "artist": "ARM＋夕野ヨシミ(IOSYS)feat. miko",
       "genre": "東方Project",
       "bpm": 175,
       "image_url": "d44aee5f4b660d3d.png",
       "sheets": {
         "sd": {
           "version": 12000,
           "version_cn": 12000,
           "date": 20130711,
           "contents": [
             {
               "level_id": 0,
               "level": [4, 4, 4, 4, 4, 3, 3, 3, 3, 3, 3, 3, 3, 3],
               "designer": null,
               "notes": [84, 30, 4, 0, 4]
             }
           ]
         },
         "dx": {
           "version": 26000,
           "version_cn": null,
           "date": 20250918,
           "contents": [
             {
               "level_id": 0,
               "level": [3, 3],
               "designer": null,
               "notes": [147, 9, 4, 6, 2]
             }
           ]
         },
         "utage": {
           "version": 24000,
           "version_cn": 24000,
           "date": 20231225,
           "contents": [
             {
               "level_id": 0,
               "level": [12.7],
               "kanji": "蛸",
               "designer": "パーフェクトホールド教室",
               "comment": "パーフェクトホールド教室",
               "notes": [58, 217, 27, 0, 7],
               "is_buddy": false,
               "notes_left": null,
               "notes_right": null
             }
           ]
         }
       }
     }
     ```
   
     

