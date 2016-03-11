如何编写NPC
编写NPC其实类似于ROOM也是可以写json格式和js格式，不过目前仅支持了js格式。例如：

```
var fm = require('framework');

var laocunzhang = fm.extend(function() {
    this.name = "老村长";
    this.desc = ""
    this.quests = {
        kill_rat : {
            target : "xinshoucun/npc/rat",
            desc : "村子南边的打谷场上是村民们晒谷子的地方，经常有老鼠光顾，请帮助村民们捕杀$(HIR) $count$ $NOR只老鼠吧。",
            type : "kill",
            count : 2,
            reward : {
                martial_exp : 10,
                social_exp : 10
            }
        }
    }
    this.add_inquiry("here", "这里", "$N对$n耐心的说道：我们的祖先多少年前迁徙到这里已经无从考证，这里依山傍水，与世无争，当真是一个世外桃源。");
    this.add_inquiry("kill_rat", "帮助捕杀老鼠", this.inquiry_kill_rat);

    this.set_tmp('lazy_init', 1);
}, fm.NPC);

laocunzhang.prototype.lazy_init = function() {
    _daemons.questd.setup_publisher(this);  
}

laocunzhang.prototype.visiable_inquiry = function(id, who) {
    if (who && who.is_player())
        return 1;
    return 0;
}

laocunzhang.prototype.inquiry_kill_rat = function(who) {
    var quest = this.quests['kill_rat'];
    if (!who.quests[quest.id])
        return _daemons.questd.accept_quest(this, who, quest);

    var killed = who.quest_kills[quest.target];
    if (killed && killed.progress == killed.total) {
        FUNCTIONS.message_vision("$N对$n一拱手，十分客气的说道：感谢" + _daemons.rankd.query_respect(who) + 
                "，鼠害虽未根除，却也会越来越少吧。", this, who);
        return _daemons.questd.quest_reward(this, who, quest);
    } else {
        return FUNCTIONS.message_vision("$N对$n笑着说道：" + _daemons.rankd.query_respect(who) + 
                "请速速到南边的打谷场去帮助村民消灭鼠害吧。", this, who);
    }
}

module.exports = laocunzhang;
```

该示例中的npc使用了**lazy_init**特性，用于初始化特殊的任务，关于任务的定义将在”任务“章节详细定义。

**add_inquiry** 的使用，使npc能够支持一些询问，调用的参数有三个，第一个是该询问的key，对于同一个npc来说，key必须是唯一的，否则后定义的询问会覆盖先定义的；第二个参数为询问的中文内容，用于界面显示；第三个参数为询问的回调函数，当用户触发该询问时，此处的回调函数会被调用。注意，第三个函数也可以是一个字符串，那么玩家出发该询问时，该字符串会被发送到此房间。

**visiable_inquiry** 函数用于控制该npc支持的询问消息对用户的可见性。不定义该函数则该npc的所有支持的询问对所有玩家均可见