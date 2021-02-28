# Работа с кодом заклинаний из фени

Для всех заклинаний можно перекрыть их логику из фени, объявив один из методов: `runVict`, `runChar`, `runArg` или `runRoom`. Выбор метода происходит в коде команды `cast` и зависит от настроек заклинания (его поля `target`) и того, с каким параметром персонаж применил данное заклинание.

Например, для заклинания `bless` в его профайле указано:
```xml
    <target>char_room obj_inv obj_room</target>
```
Это означает, что благословить можно как персонажа, так и предмет в своем инвентаре или рядом в комнате. Если выполнена команда `c bless barrel`, вызовется метод `runObj`, а если выполнить `c bless` или `c bless grigoriy`, вызовется метод `runVict`.

Для заклинаний, у которых есть несколько таких методов run, можно перекрыть как все, так и только некоторые -- в последнем случае будет просто вызван исходный метод из С++.

Для перекрытия логики заклинания достаточно в сценарии выполнить такое присваивание:
```javascript
.Spell("bless").runObj = function() { 
    ch.act("Заклинание {g%s{x вызвано для {W%O2{x на уровне {C%d{x.", spell.rname, obj, level); 
}
```
После этого исходный метод из С++ вызываться не будет, даже если внутри `runObj` пустота, будьте осторожны.

Самый простой способ перекрыть заклинание из фени -- воспользоваться редактором умений `skedit` и его командой `fenia runObj`, `fenia runVict`. При этом тема сценария будет автоматически установлена в `spell/bless/runObj`, что позволит легко искать все такие методы командой `cs list <фильтр>`. Сценарии заклинаний автоматически сохраняются на диск в каталоге `fenia/spell/...`.

## Поля и методы, доступные изнутри методов run

Для краткости записи в методы run* ничего не передается в параметры, вместо этого все необходимые поля и методы доступны изнутри run* (так называемый контекст вызова заклинания, который становится полем `this`).
Полный список доступных полей и методов можно найти [на сайте во вкладке Умения](https://dreamland.rocks/feniaapi.html#skillspell).
Вот несколько примеров:

* `vict` - цель заклинания для метода `runVict`, в других методах равна `null`. Это поле можно переприсвоить, тогда поменяется и цель заклинания. Вспомогательные методы наподобие `damage()`, `savesSpell` всегда работают с текущим `vict`.
* `obj` - цель заклинания для метода `runObj`, в других методах равна `null`.
* `arg` - цель заклинания для метода `runArg`, в других методах равна `null`.
* `room` - цель заклинания для метода `runRoom`, в других методах равна `null`.
* `dam` - текущие повреждения. Устанавливаются как напрямую: `dam = dam + 30;`  так и через вызов методов `calcDamage()`. Метод `calcDamage` автоматически вызовется для каждого витка цикла у функции `damageRoom` или в самом начале метода `runVict`.



## Примеры заклинаний

### Метод runVict с побочными эффектами и нестандартной логикой

```javascript
.Spell("bluefire").runVict = function() {
    if (!ch.is_npc() && !ch.neutral) {
        vict = ch;
        msgChar("Твой {CГолубой огонь{x оборачивается против тебя!");
    }

    if (.chance(50)) {
        savesSpell(.tables.damage_table.fire);

        if (vict != ch) {
            msgNotVict("Голубой огонь %1$C2 {Rобжигает{x %2$C4!");
            msgVict("Голубой огонь %1$C2 {Rобжигает{x тебя!");
            msgChar("Твой Голубой огонь {Rобжигает{x %2$C4!");
        } else {
            msgChar("Твой Голубой огонь {Rобжигает{x тебя!");
            msgRoom("%1$^C1 {Rобжигается{x своим голубым огнем.");
        }

        damage(.tables.damage_table.fire);
        effectFire(vict);

    } else {
        savesSpell(.tables.damage_table.cold);

        if (vict != ch) {
            msgNotVict("Голубой огонь %1$C2 {Cобмораживает{x %2$C4!");
            msgVict("Голубой огонь %1$C2 {CCобмораживает{x тебя!");
            msgChar("Твой Голубой огонь {Cобмораживает{x %2$C4!");
        } else {
            msgChar("Твой Голубой огонь {Cобмораживает{x тебя!");
            msgRoom("%1$^C1 {Cобмораживается{x своим голубым огнем.");
        }

        damage(.tables.damage_table.cold);
        effectCold(vict);
    }
}

```

### Метод runRoom c нестандартным вычислением повреждений

```javascript
.Spell("earthquake").runRoom = function() {
    msgChar("Земля дрожит под твоими ногами!");
    msgRoom("%1$^C1 вызывает ураган и землетрясение.");
    msgArea("Земля слегка дрожит под твоими ногами.");

    damageRoom(function() { // not ch, not safe, 50% chance for mirrors
        if (vict.flying)
            return;

        if (vict.in_room.sector_type == .tables.sector_table.mountain)
            dam = dam * 4;
        else if (vict.in_room.sector_type == .tables.sector_table.city)
            dam = dam * 3;
        else if (vict.in_room.sector_type == .tables.sector_table.inside)
            dam = dam * 2;

        damage();

        if (.chance(skill.effective(ch) / 2)) {
            vict.wait = 2 * 12;
            vict.position = .tables.position_table.rest;
        }
    });

    // TODO find grave item and destroy it
}
```

### Метод runRoom с применением эффектов на комнату и на окружающих

```javascript
.Spell("scream").runRoom = function() {

	if (ch.isAffected("scream")) {
		ch.act("Ты сдавленно хрипишь.");
		return;
	}
	
	msgChar("Ты пронзительно кричишь, сотрясая все вокруг!");
	msgRoom("%1$^C1 пронзительно кричит, сотрясая все вокруг!");  
	msgArea("До тебя доносятся пронзительные вопли.");
	
	dam = .dice(level, 20); // TODO calc damage from caster's hp
	effectScream(); // called for the whole room
	
	// Remember original level and damage.
	state.level = level;
	state.dam = dam;
	
	damageRoom(function() { // called for all unsafe victims in the room
	
		// Reset level and damage back to original for every victim.
		level = state.level; 
		dam = state.dam;
		
		if (!savesSpell())
			vict.wait = 2 * 12; // 2 battle ticks
		else {
			dam = dam / 2; // divide by 2 again to get dam/4.
			level = level / 2;
		}
		
		effectScream(); // called for the current victim
	});  
}
```