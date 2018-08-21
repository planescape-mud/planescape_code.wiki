События, которые могут быть прикреплены к мобам.
***
`onGreet = function(mob, walker, direction)` 
- Событие вызывается тогда, когда к мобу **mob** зашло существо **walker** с направления **direction**

**mob** - моб, к которому прикреплено событие

**walker** - существо, которое вошло к мобу mob

**direction** - направление, откуда пришло существо walker
***
`onExtract = function(mob, fTotal)`
- Событие вызывается при уничтожении экземпляра моба
***
`onBribe = function(mob, ch, amount)`
- Вызывается, когда мобу **mob** игрок **ch** дал **amount** денег
***
`onListen = function(mob, ch)`
- Вызывается, когда игрок **ch** набрал команд слушать имя **mob**
***
`onTick = function(mob)`
- Вызывается каждую минуту
***
`OnEntry = function(mob)`
- Вызывается, когда mob перешел в другую комнату
***
`OnCommand = function(mob, actor, cmd, line)`
- Вызывается, когда персонаж **actor** ввел команду **cmd** с аргументами **line** рядом с мобом **mob**
***
`OnReset = function()`
- Вызывается при перезагрузке зоны
***
`OnKill = function(ch, victim)`
- Вызывается, когда персонаж **ch** убил жертву **victim**
***
`OnDeath = function(ch, killer)`
- Вызывается, когда персонажа **ch** убил **killer**
***
`OnSpeech = function(listener, talker, msg)`
- Вызывается, когда персонаж **talker** произнес фразу **msg** рядом с мобом **listener**






