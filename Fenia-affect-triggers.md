# Триггера обработчиков аффектов

Эти триггера вызовутся в определенных ситуациях для аффектов, висящих на персонаже, предмете или комнате.
Обработчик аффекта, от которого вызвался триггер, всегда доступен изнутри триггера как переменная this.

Пример обработчика, который вызовется, когда персонаж `looker` смотрит на персонажа `ch`, на котором висит аффект `cutie pie`:

```javascript
.AffectHandler("cutie pie").onLook=function(ch,af,looker) { 
    looker.act("%^C1 просто очаровашка, и так еще %d часа.", ch, af.duration); 
    ch.act("%^C1 в полном восторге от тебя.", looker); 	
}
``` 

> Если из триггера вернуть false, то после него попытается вызваться стандартный обработчик из С++ кода, если он определен. Если же вернуть true, то на этом выполнение прервется.


## Список триггеров

`onRemoveRoom(room, af)` - аффект af снимается с комнаты room

`onRemoveChar(ch, af)` - аффект af снимается с персонажа ch

`onRemoveObj(obj, af)` - аффект af снимается с предмета obj

`onUpdateRoom(room, af)` - вызывается раз в минуту, для аффекта af, висящего на комнате room

`onUpdateChar(ch, af)` - вызывается раз в минуту, для аффекта af, висящего на персонаже ch

`onUpdateObj(obj, af)` - вызывается раз в минуту, для аффекта af, висящего на предмете obj

`onSpecObj(obj, af)` - вызывается раз в 4 секунды, для аффекта af, висящего на предмете obj

`onGet(obj, af, actor)` - вызывается для аффекта af, висящего на предмете obj, когда его берет персонаж actor

`onEntryRoom(room, af, ch)` - для аффекта af, висящего на комнате room, триггер вызовется, когда персонаж ch входит в эту комнату

`onEntryChar(ch, af)` - для аффекта af, висящего на персонаже ch, триггер вызовется, когда персонаж входит в какую-то комнату (ch.in_room)

`onLeave(room, ch, af)` - для аффекта af, висящего на комнате room, триггер вызовется, когда персонаж ch покидает эту комнату

`onDispel(ch, af)` - вызовется при попытке сбить с персонажа ch аффект af с помощью умения 'dispel affects'

`onLook(ch, af, looker)` - вызовется для аффекта af, висящего на персонаже ch, когда на него посмотрит персонаж looker

`onSmellRoom(room, af, sniffer)` - вызовется для аффекта af, висящего на комнате room, когда персонаж sniffer понюхает воздух в этой комнате

`onSmellChar(ch, af, sniffer)` - вызовется для аффекта af, висящего на персонаже ch, когда его понюхает персонаж sniffer

`onSmellObj(obj, af, sniffer)` - вызовется для аффекта af, висящего на предмете obj, когда его понюхает персонаж sniffer

`onPourOut(obj, af, actor, container, liqname, amount)` - персонаж actor вылил из сосуда container жидкость под названием liqname в количестве amount, облив этой жидкостью того, кто несет предмет obj.

`onSaves(ch, af, vict, save, damtype)` - вызовется для аффекта af, висящего на персонаже ch, при расчете спассброска для жертвы vict и типа повреждений damtype. Из триггера необходимо вернуть новое значение спассброска или null, если хотим воспользоваться расчетами по умолчанию.

`onStopfol(ch, af)` - вызовется для аффекта af, висящего на персонаже ch, когда тот перестает следовать за ch.master

`onDescr(room, ch, af)` - вызовется для аффекта af, висящего на комнате room, когда ее описание выводится персонажу ch (строка, которую возвращают из этого триггера, добавится в конец описания комнаты).

`onFightChar(ch, af, victim)` - вызывается каждый баттл-тик (3 секунды) для аффекта af, висящего на персонаже ch, когда он сражается с victim.

`onHit(ch, af, attacker, dam, damType, wield)` - вызовется для аффекта af, висящего на персонаже ch. Персонаж attacker нанес ch повреждения размером dam, типом дамаги damType и оружием wield (wield==null при сражении голыми руками).

`onImmune(ch, af, attacker, dam, damType, wield, dam_flag, skillName)` - вызовется для аффекта af, висящего на персонаже ch. Перекрывает стандартный подсчет уязвимостей, сопротивляемостей и иммунитета. Здесь персонаж attacker пытается нанести ch dam единиц повреждений типа damType (таблица .tables.damage_table), используя оружие wield и/или навык skillName, wield равно null для неоружейных атак. Вернуть надо результирующие повреждения (например, dam без изменений или dam*2 для сильной уязвимости).

## Примеры

### `onUpdateChar`: нанести повреждения каждую минуту

Типичные аффекты, которым нужен такой триггер, это яд, чума и другие болезни.

```javascript
.AffectHandler("poison").onUpdateChar = function(ch, af) {
    var poison_damage, modifier;

    if (!(ch.affected_by & .tables.affect_flags.poison))
        return;

    if (ch.slow)
        return;

    ch.recho("%^C1 дрожит и испытывает боль.", ch);
    ch.act("Ты дрожишь и испытываешь боль.");

    if (ch.level < 20)
        poison_damage = af.level * .number_range(1, 2);
    else if (ch.level < 40)
        poison_damage = af.level * .number_range(1, 4);
    else
        poison_damage = af.level * .number_range(1, 5);

    modifier = .interpolate(ch.modifyLevel, 1, 103, 5, 20);

    poison_damage = .max(3, poison_damage * modifier / 10);

    ch.act("[debug] poison_damage=%d, modifier=%d", poison_damage, modifier);
    
    af.damage(ch, poison_damage, af.type, "poison", "spell");

    return true;
}
```



