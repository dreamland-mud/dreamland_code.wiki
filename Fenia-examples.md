Свалка примеров, как выполнить ту или иную задачу на Фене.

## Проверить, есть ли у персонажа какое-то оружие
```javascript
if (ch.get_eq_char("wield") != null) {
    // ...
}

```

## Выяснить параметры оружия персонажа
Для этого найдем предмет в локации `wield`, проверим, что это оружие, и проанализируем его параметры.
```javascript
var w, damtype, ave;

w = ch.get_eq_char("wield");
if (w != null && w.item_type == .tables.item_table.weapon) {
    ch.act("%^O1 имеет тип удара %s и среднее повреждение %d.",
                     w,
                     .tables.weapon_flags.name(w.value3),
                     w.ave);

    if (w.value3 == .tables.weapon_flags.pierce
        || w.value3 == .tables.weapon_flags.stab)
    {
        ch.act("Это оружие отлично подходит для удара в спину.");
    }
}

```

## Повесить аффект, изменяющий особенности оружия, например, winters touch
Этот аффект сделает оружие обмораживающим на 10 тиков.

```javascript
var af;

af.type = "winters touch";
af.where = .tables.affwhere_flags.weapon;
af.level = 50;
af.duration = 10;
af.bitvector = .tables.weapon_type2.frost;

obj.affectAdd(af);
```

Предварительно неплохо бы проверить, не обладает ли оружие уже какими-то необычными свойствами:
```javascript
if (obj.hasWeaponFlag("flaming shocking frost"))
    return;
```

## Повесить простой аффект на персонажа, например, backguard

Этот аффект ничего не изменяет (не задействованы поля `location`, `modifier` и т.д.), но на него есть проверка из умений `blackjack` и ему подобных.

```javascript
var af;

af.type = "backguard";
af.level = ch.modifyLevel;
af.duration = 2;
ch.affectAdd(af);
```

Более компактная запись:
```javascript
// Создать и повесить на персонажа аффект на 2 тика.
ch.affectAdd(
         .Affect("backguard", ch.modifyLevel, 2));
```
