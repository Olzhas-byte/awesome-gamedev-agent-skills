# Динамическая сложность (DDA) и «AI Director» для кооператива на 4 игроков

Актуально на 2026-11-27. Маркировка достоверности в тексте:
- **[ДОК]** — первичный источник (слайды/статья разработчика, научная статья).
- **[СООБЩЕСТВО]** — вики, моды, гайды, реверс-инжиниринг; цифры могут устареть с патчами.
- **[ПРЕДЛОЖЕНИЕ]** — мой собственный дизайн, не факт из источников.
- **[ПО ПАМЯТИ]** — известно мне без проверенного в этой сессии источника; вынесено в «Gaps».

Замечание о методике: первичные слайды Booth (Valve) и статья Hunicke (Hamlet) прочитаны в оригинале (PDF извлечён в текст). Вики Lethal Company (miraheze, fandom), Phasmophobia (fandom), R.E.P.O. (fandom) и гайд speedrun.com по RE4 вернули 403/402 — их содержание известно только по поисковым выжимкам, это отмечено по месту.

## 1. Left 4 Dead AI Director: как именно он работает

### Takeaway
Director L4D не меняет «силу» врагов: он оценивает грубую «эмоциональную интенсивность» каждого выжившего, берёт максимум по четырём и переключает популяцию угроз между полной и минимальной по циклу Build Up → Sustain Peak → Peak Fade → Relax. По словам Booth, меняется частота (темп), а не амплитуда (сложность).

### Cited Findings

**Алгоритм Adaptive Dramatic Pacing [ДОК]**
- Алгоритм в четыре шага: оценить «эмоциональную интенсивность» каждого выжившего; отслеживать максимум интенсивности среди всех 4; если интенсивность слишком высока — на время убрать крупные угрозы; иначе создавать «интересную популяцию угроз» — [Booth, The AI Systems of Left 4 Dead (Valve, 2009)](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Цель — пики и провалы интенсивности «по образцу проверенного темпа Counter-Strike» — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Интенсивность выжившего — одно число. Растёт: при уроне от заражённых (пропорционально урону); когда игрок выведен из строя (incapacitated); когда заражённые стягивают/сталкивают игрока с уступа; когда рядом умирает заражённый (обратно пропорционально расстоянию) — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Интенсивность затухает к нулю со временем, но НЕ затухает, пока заражённые активно атакуют этого выжившего — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)

**Четыре фазы [ДОК]**
- Build Up: полная популяция угроз, пока интенсивность не пересечёт порог пика — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Sustain Peak: полная популяция ещё 3–5 секунд после пика; гарантирует минимальную длительность нарастания — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Peak Fade: переключение на минимальную популяцию и ожидание, пока интенсивность не выйдет из пикового диапазона. Состояние нужно, чтобы текущий бой доигрался, не съедая время Relax: Relax не начнётся, пока не наступит естественная пауза — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Relax: минимальная популяция 30–45 секунд ЛИБО пока выжившие не продвинутся достаточно далеко к следующему убежищу, затем снова Build Up — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Полная популяция = Wanderers + Mobs + Special Infected. Минимальная = нет Wanderers, пока команда не «успокоится»; нет Mobs; нет новых Special (уже существующие могут атаковать) — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Боссы (Tank, Witch) адаптивным темпом НЕ затрагиваются: без них общий темп страдает слишком сильно, а сами они и задуманы как смена темпа — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Выводы Booth: «алгоритм регулирует темп, а не сложность — амплитуда не меняется, меняется частота»; оценка интенсивности «грубая, но итоговый темп работает»; пики получаются надёжно, но время и место каждый раз разные — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)

**Процедурная популяция («Structured Unpredictability») [ДОК]**
- Инструменты: навигационная сетка, Flow Distance, потенциальная видимость, Active Area Set — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Flow Distance — путевое расстояние от стартового убежища до каждой области навмеша; кратчайший путь до выхода = «Escape Route». Используется как метрика расстановки врагов и лута и для ответа «эта точка впереди или позади группы» — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Active Area Set (AAS) — набор областей навмеша вокруг команды; Director создаёт/уничтожает популяцию по мере движения AAS, что даёт сотни врагов на малом пуле сущностей — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Structured Unpredictability = суперпозиция нескольких функций популяции, где место и/или время варьируются в заданных дизайнером пределах; «не чисто случайно и не детерминированно равномерно» — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Частоты слоёв: Wanderers — высокая; Mobs (20–30 разъярённых обычных заражённых) — средняя; Special — средняя; боссы — низкая; тайники с оружием — низкая; расходники — средняя — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Wanderers: в каждой области хранится счётчик N, заданный при (ре)старте карты из длины Escape Route и желаемой плотности. Область вошла в AAS — создать N; вышла (или мобу нужны участники) — удалить и вернуть в N. N обнуляется, когда область становится видимой любому выжившему и когда Director в Relax — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Mobs: случайный интервал 90–180 секунд на Normal; рвота Boomer форсирует моб и сбрасывает интервал; размер моба растёт от минимума сразу после спавна к максимуму со временем, чтобы сбалансировать частые подряд идущие мобы — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Special Infected: индивидуальные случайные интервалы; спавн в области AAS, невидимой команде и подходящей классу (Boomer — впереди, так как медленный; Smoker — выше команды) — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- 75% мобов приходят сзади (по flow distance), потому что с Wanderers и Special/Boss команда обычно сражается впереди; запасной вариант — любая валидная область AAS — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Боссы: расставляются каждые N единиц вдоль Escape Route ± случайное смещение при (ре)старте карты; три события (Tank, Witch, «ничего») тасуются и раздаются; повторы подряд запрещены — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Лут: дизайнер размещает много возможных точек, Director выбирает, какие реально существуют (предсказуемость мест здесь полезна, решает проблемы постановки предметов) — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Мотивация: статическая расстановка убивает реиграбельность — игроки заучивают позиции, появляется «оптимальная стратегия», кооперация вырождается в гонку — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)

**Псевдокод (реконструкция строго по слайдам; численные пороги интенсивности в слайдах НЕ даны)**
```
// на каждого выжившего
on_damage(s, dmg):        s.intensity += K_DMG * dmg
on_incapacitated(s):      s.intensity += K_INCAP
on_ledge_pull(s):         s.intensity += K_LEDGE
on_enemy_died_near(s, d): s.intensity += K_KILL / max(d, D_MIN)
tick(s, dt):
    if not s.is_being_engaged: s.intensity = max(0, s.intensity - DECAY * dt)

team_intensity = max(s.intensity for s in survivors)   // максимум, не среднее

switch state:
  BUILD_UP:     population = FULL
                if team_intensity >= PEAK: state = SUSTAIN_PEAK; t = rand(3,5)
  SUSTAIN_PEAK: population = FULL
                if (t -= dt) <= 0: state = PEAK_FADE
  PEAK_FADE:    population = MINIMAL
                if team_intensity < PEAK_RANGE_LOW: state = RELAX; t = rand(30,45); flow0 = team_flow
  RELAX:        population = MINIMAL
                if (t -= dt) <= 0 or team_flow - flow0 >= RELAX_MAX_FLOW: state = BUILD_UP
// боссы спавнятся независимо от state
```

### Inferences
- Ключевые решения, переносимые в любую кооп-игру: (а) агрегация через max, а не среднее — один паникующий игрок достаточен для «пика»; (б) запрет затухания во время боя; (в) отдельное состояние Peak Fade, чтобы отдых начинался только после реальной паузы; (г) выход из Relax по продвижению, чтобы быстрые команды не получали бесплатный коридор.
- Director L4D реактивен только «вниз» (снимает давление при перегрузе). Он НЕ усиливает игру из-за того, что команда близка к победе — это важное отличие от запрошенной идеи «ближе к победе → сложнее».
- Интенсивность L4D измеряет только боевой стресс. Для хоррора без постоянного боя (Lethal Company/R.E.P.O.) нужны иные сигналы: близость монстра, видимость, преследование (ср. menace gauge в Alien: Isolation, раздел 2).

### Gaps
- Конкретные числа порога пика, скорости затухания и коэффициентов прироста в слайдах отсутствуют. [ПО ПАМЯТИ]: в VScript-документации L4D2 есть параметры DirectorOptions (IntensityRelaxThreshold, RelaxMinInterval/RelaxMaxInterval, RelaxMaxFlowTravel, SustainPeakMinTime/MaxTime, MobSpawnMinTime/MaxTime, CommonLimit и т. п.) — в этой сессии по Valve Developer Community не проверено; значения по умолчанию не подтверждены.
- Доклад «Replayable Cooperative Game Design: Left 4 Dead» (GDC 2009) найден ([PDF](https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ReplayableCooperativeGameDesign_Left4Dead.pdf)), но не прочитан — его содержание здесь не цитируется.
- «AI Director 2.0» в L4D2 (погода, изменение маршрута уровня) упоминается во вторичных источниках; первичного описания алгоритма не найдено.

## 2. Другие задокументированные системы

### Takeaway
Хорошо задокументированы Alien: Isolation (menace gauge, режиссёр + мозг чужого), Hamlet (вероятностное предсказание «дефицита» здоровья) и формула Risk of Rain 2 (сложность от времени, числа игроков и пройденных этапов). По RE4 доступен только фанатский реверс; по директорам Vermintide/Darktide официального описания внутренностей не найдено.

### Cited Findings

**Alien: Isolation [ДОК — статья Tommy Thompson (AI and Games) на Game Developer по материалам Creative Assembly]**
- Две системы управления: «макро» Director-AI и «микро» Alien-AI. Режиссёр всегда знает, где игрок, и периодически подсказывает чужому область поиска, но чужой обязан найти игрока сам — его можно обмануть — [Game Developer: The Perfect Organism](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- Menace gauge похож на «стресс» L4D, но растёт не от атак, а от близости и напряжения: чужой на расстоянии короткой ходьбы; игрок видит чужого; чужой близко на датчике движения и может быстро добраться (если он близко на датчике, но в другой комнате — рост медленнее) — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- На пике menace режиссёр отводит чужого — в соседние зоны или в вентиляцию («back stage»), причём в вентиляцию впереди по вероятному маршруту игрока; это даёт передышку и окно для продвижения — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- Система «работ» (job system, utility-подход): каждой работе заданы задача, место и приоритет; приоритет определяет, доделает ли чужой текущее действие или прервётся — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- Дерево поведения: 100+ узлов, около 30 верхнеуровневых; часть веток заблокирована на старте и открывается по условиям — создаётся впечатление, что чужой «учится». Условия разблокировки никогда не завязаны на смерти игрока (это давало бы нечестное, необъяснимое преимущество); есть триггеры-подстраховки в заданных точках кампании — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- Повторный разбор той же системы — [Game Developer: Revisiting the AI of Alien: Isolation](https://www.gamedeveloper.com/design/revisiting-the-ai-of-alien-isolation)

**Hamlet (Hunicke & Chapman) [ДОК — научная статья, прочитана в оригинале]**
- Система DDA на движке Half-Life; использует теорию запасов и исследование операций: здоровье/патроны рассматриваются как «инвентарь», враги — как «спрос» — [Hunicke & Chapman, Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Урон моделируется распределением вероятностей; «дефицит» (shortfall) наступает, когда спрос превышает запас. Ожидаемый дефицит — кумулятивная вероятность того, что урон превысит текущий запас z; считается через erf (нормальное приближение) — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Допущение статьи: вероятность попадания в данный момент независима от предыдущих — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Два класса воздействий. Реактивные — меняют элементы «на сцене» (враги, уже заметившие игрока): точность/урон атак, сила оружия, уровень здоровья. Проактивные — меняют элементы «за сценой»: тип, порядок спавна, здоровье, точность, урон и «упаковку» ещё не появившихся врагов — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Компромисс: реактивные правки рискуют быть замеченными; проактивные происходят «за кулисами», но могут потребовать дополнительной реактивной коррекции и вызвать «спираль изменений» — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Если система вмешивается каждый раз одинаково, игрок это распознаёт; система учитывает, сколько раз уже вмешивалась — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Две политики: Comfort Zone (частые вмешательства, «заботливая нянька», игрок держится в безопасном коридоре) и Discomfort Zone (для опытных — игрок удерживается ближе к краю) — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Набор действий: подбросить аптечку в сцену; усилить патроны игрока; снизить точность или силу вражеских атак; снизить стартовую силу и здоровье ещё не появившихся врагов. Вмешательства итеративные, малыми шагами — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)

```
// Hamlet: оценка дефицита здоровья
mu, sigma = наблюдаемые среднее и ст. отклонение урона за интервал
p_shortfall = 1 - Phi((z - mu*T) / (sigma*sqrt(T)))   // z = текущее здоровье, T = горизонт
if p_shortfall > THRESHOLD and interventions_recent < LIMIT:
    apply(choose(policy, [drop_health, buff_ammo, nerf_enemy_accuracy, weaken_pending_spawns]))
```
(Форма с Phi — моя запись нормального приближения из статьи; порог THRESHOLD в прочитанном фрагменте не извлечён.)

**Resident Evil 4 — скрытый ранг [СООБЩЕСТВО]**
- Скрытый механизм подстраивает сложность под результативность игрока; описан Mark Brown (GMTK) и в прессе — [Engadget](https://www.engadget.com/2015-06-03-resident-evil-4-difficulty.html)
- По фанатскому разбору: отдельный «action score» в диапазоне от −5000 до 5000 по боевой результативности; в Mercenaries ранг стартует с 4 и растёт до 11; убийство врага +100, босса +300 — [Reddit-разбор (зеркало)](https://pol1.lr.ggtyler.dev/r/residentevil4/comments/12myv5i/general_overview_of_difficulty_adjustment_da/jgcfp5b/?context=3)
- Смерти (game over) дают потерю очков, зависящую от ранга; в определённых местах ранг сбрасывается к значению по умолчанию для выбранной сложности — [speedrun.com: Rank / Difficulty adjustment analysis](https://www.speedrun.com/re4pc07/guides/qorc9) (страница вернула 403, известно по выжимке)
- Выбранная сложность задаёт стартовый ранг и его верхнюю/нижнюю границы; Professional якобы закреплён на максимуме — пользовательское утверждение, не официальное — [Steam discussion](https://steamcommunity.com/app/2050650/discussions/0/3781372783232223649/)
- По сообщению на основе датамайна, Resident Evil Requiem использует 10 скрытых рангов за 4 выбираемыми сложностями — [Twisted Voxel](https://twistedvoxel.com/resident-evil-requiem-has-dynamic-difficulty-system-how-it-works/)

**Risk of Rain 2 — сложность от времени [СООБЩЕСТВО, вики по коду игры]**
- Коэффициент сложности: `playerFactor = 0.7 + 0.3 × playerCount`; `timeFactor = 0.0506 × difficultyValue × playerCount^0.2`; `stageFactor = 1.15^stagesCompleted`; пересчитывается постоянно — [RoR2 Wiki: Difficulty](https://riskofrain2.fandom.com/wiki/Difficulty)
- Сборка (описание автора мода): `difficulty = (playerFactor + minutes × timeFactor) × stageFactor` — [Thunderstore: StageBasedProgression](https://thunderstore.io/package/FROG_MAN/StageBasedProgression/)
- Уровень врагов: `enemyLevel = 1 + (coeff − playerFactor) / 0.33` — [RoR2 Wiki: Level](https://riskofrain2.wiki.gg/wiki/Level)
- Каждый пройденный этап умножает сложность на 1.15, то есть этапы важнее времени — [rndthursday.com](https://rndthursday.com/how-difficulty-works-risk-of-rain-2/)

**Vermintide 2 / Darktide [пресса и сообщество; внутренности не задокументированы]**
- Director Vermintide 2 собирает орду и спавнит её в ответ на то, как играет команда — [PC Gamer](https://www.pcgamer.com/with-new-enemies-new-loot-and-mod-support-warhammer-vermintide-2-is-your-next-big-co-op-game)
- Гайд утверждает, что директор отслеживает прогресс, результативность и «уровень стресса» команды и может эскалировать, когда команда справляется хорошо — [ludo.guide](https://www.ludo.guide/guide/warhammer-vermintide-2/mastering-the-director-system-enemy-spawns-and-pacing) (неофициально)
- Fatshark: специалисты — ключевые источники пиков угрозы, их атаки способны закончить матч, если их игнорировать — [Fatshark dev blog: Darktide 101](https://forums.fatsharkgames.com/t/darktide-101-enemy-design-and-prototyping-dev-blog/98452)
- Жалобы игроков на непоследовательность директора («перепады настроения») — [Fatshark forums](https://forums.fatsharkgames.com/t/ai-director-sucks-now/88987)

**Rubber-banding (общее определение)**
- Соперники ускоряются, когда игрок лидирует, и замедляются, когда отстаёт; реакция масштабируется с разрывом — [Game Developer: More Than Meets the Eye](https://www.gamedeveloper.com/design/more-than-meets-the-eye-the-secrets-of-dynamic-difficulty-adjustment)

### Inferences
- Системы делятся на три семейства: (1) темповые директоры с обратной связью по стрессу (L4D, Alien: Isolation); (2) скрытый ранг по результативности (RE4, Hamlet); (3) разомкнутая эскалация без обратной связи (Risk of Rain 2: время и этапы). Для «ближе к победе → сложнее» нужно сочетание (1) и (3).
- Правило Alien: Isolation «не усиливать врага из-за смертей игрока» и правило Hamlet «не вмешиваться одинаково каждый раз» — прямые требования к реализации.

### Gaps
- Hunicke, «The Case for Dynamic Difficulty Adjustment in Games» (2005): [ПО ПАМЯТИ] порог вмешательства при вероятности смерти выше 40%, добавка 15 единиц здоровья, игроки не замечали подстройку — в этой сессии первоисточник не найден, цифры не подтверждены.
- Mario Kart (распределение предметов по позиции), теория потока Csikszentmihalyi, Warframe, Deep Rock Galactic (кроме упоминаний), Helldivers 2 Game Master («Joel») — целевого поиска не хватило; надёжных источников в этой сессии нет. [ПО ПАМЯТИ]: Game Master Helldivers 2 — человек/команда, вручную ведущие галактическую войну (метауровень, а не спавны внутри миссии); DRG спавнит рои по таймеру и имеет финальный рой при эвакуации — не проверено.
- Официального описания Conflict Director (Fatshark) не найдено.

## 3. Как масштабируют опасность Lethal Company, R.E.P.O., Content Warning, PEAK, Phasmophobia

### Takeaway
Ни одна из этих игр, по найденным данным, не использует адаптивный директор в духе L4D: опасность растёт по разомкнутым кривым (время суток, номер уровня, квота) и по ресурсу, который игроки сами расходуют (рассудок). Подтверждённая «финальная погоня» есть в R.E.P.O.: после последней эвакуации монстры стягиваются звуком и возрождаются за 1 секунду.

### Cited Findings

**Lethal Company [СООБЩЕСТВО — документация модов и вики по декомпилированному коду]**
- Кривые спавна привязаны к доле прошедшего дня (0..1). Пример из документации мода: первые 60% дня почти никто не появляется, в последние 40% — много — [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/)
- Вероятность выбора типа врага = вес типа / сумма весов; вес = rarity × шанс спавна в текущее время (для некоторых ещё × falloff) — [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/)
- Бюджет мощности: у каждого врага power level; сумма по живым не может превысить максимум уровня. Убийство врага освобождает бюджет — [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/); [Fextralife: Power Level and Spawn Caps](https://lethalcompany.wiki.fextralife.com/Lethal_Company_Enemies)
- Число внутренних спавнов за волну берётся из Indoor Spawn Probability Curve луны в момент волны; враги добавляются до достижения лимита мощности — [Lethal Company Wiki: Mechanics](https://lethal.miraheze.org/wiki/Mechanics) (403, по выжимке)
- Конфликт: вики говорит, что число ограничено свободными вентиляциями (с минимумом и потолком 20); документация мода — что число вентиляций не ограничивает спавн — [Wiki: Mechanics](https://lethal.miraheze.org/wiki/Mechanics); противоречит [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/). Вероятно, разные версии игры.
- День начинается около 7:39, цикл спавна стартует сразу с назначения врагов на вентиляции; волны идут строго по расписанию; ванильный off-by-one баг сэмплировал кривые не в то время суток — [SpawnCycleFixes](https://thunderstore.io/c/lethal-company/p/ButteryStancakes/SpawnCycleFixes/)
- Falloff по количеству: существующие hoarding bugs и пчёлы снижают шанс новых; baboon hawks, nutcrackers и masked — наоборот повышают — [SpawnCycleFixes](https://thunderstore.io/c/lethal-company/p/ButteryStancakes/SpawnCycleFixes/); кривая falloff считается от (число существующих / 10) — [Fextralife](https://lethalcompany.wiki.fextralife.com/Lethal_Company_Enemies)
- Наблюдение игроков: снаружи монстры появляются позже и чаще к вечеру, внутри — могут с самого начала дня — [Steam discussion](https://steamcommunity.com/app/1966720/discussions/0/4032472803479901092)

```
// Lethal Company, реконструкция по источникам сообщества
каждый spawn_wave (по расписанию в течение дня):
    t = доля_дня (0..1)
    n = round(indoorCurve.Evaluate(t) + случайный разброс)     // точная формула не извлечена
    repeat n раз:
        candidates = типы, у которых power <= maxPower - currentPower и count < maxCount
        weight[e] = e.rarity * e.probabilityCurve.Evaluate(t) * (e.useFalloff ? e.falloff.Evaluate(count[e]/10) : 1)
        e = weighted_random(candidates, weight)
        назначить e на вентиляцию с задержкой; currentPower += e.power
```

**R.E.P.O. [СООБЩЕСТВО]**
- Враги разделены на три тира по угрозе; на уровнях 3–5 появляется по одному существу каждого тира — [Substack: REPO Monster Spawn Rates and Tiers](https://haplogamingcook.substack.com/p/repo-monster-spawn-rates-and-tiers)
- Число точек эвакуации растёт с уровнем: 1 на уровне 1, 2 на уровнях 2–3, 3 на уровнях 4–5, 4 с уровня 6 — [GamerBlurb](https://gamerblurb.com/articles/repo-difficulty-scaling-explained) (цифры целей в статье непоследовательны)
- Число монстров на уровне растёт с числом требуемых эвакуаций — [Dot Esports](https://dotesports.com/indies/news/all-maps-in-r-e-p-o)
- От номера уровня зависят (по списку параметров мода): размер карты, число точек эвакуации, общая ценность карты, сложность квоты, число врагов по тирам 1/2/3, здоровье врагов — [Thunderstore: LevelScaling](https://thunderstore.io/c/repo/p/Swaggies/LevelScaling/) (это перечень настраиваемого, а не ванильные значения)
- Финальная эвакуация: грузовик несколько раз за ~10 секунд издаёт очень большой «звуковой пузырь», стягивающий монстров; таймер респавна монстров становится 1 секунда; сами в комнаты точек эвакуации монстры не заходят, если их не привлёк игрок — [R.E.P.O. Wiki: Final Extraction](https://repo-2025horror.fandom.com/wiki/Final_Extraction) (402, по выжимке)
- Монстры не идут прямо к игрокам, а реагируют на звуковые пузыри; все возрождаются почти мгновенно (1 с) — [Item Level Gaming](https://itemlevel.net/r-e-p-o-spawning-vision-noise-detection-explained/)
- Другой гайд: после последней эвакуации монстры 12 секунд «кемпят» грузовик — [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3582710295) (расходится в деталях с вики)

**Phasmophobia [СООБЩЕСТВО]**
- Порог охоты у большинства призраков — средний рассудок команды 50%; среднее считается по всем живым игрокам (внутри и снаружи), мёртвые не учитываются; ниже порога охоты начинаются случайно — [Phasmophobia Wiki: Hunt](https://phasmophobia.fandom.com/wiki/Hunt) (402, по выжимке)
- Исключения: Mare — 60% в темноте / 40% на свету; Onryo — 60%; Yokai — 80%, если рядом говорят голосом; Thaye — от 75%, минус 6 за шаг «возраста»; Banshee учитывает рассудок только своей цели, а не среднее — [Ginx: Hunt Sanity Thresholds](https://www.ginx.tv/en/ghost-hunt-sanity-thresholds)
- По Demon источники расходятся: 65% или 70% — [Steam discussion](https://steamcommunity.com/app/739630/discussions/0/3112530528197824194)

**PEAK [СООБЩЕСТВО]**
- Туман начинает подниматься, когда все скауты прошли заданную высоту/дистанцию в биоме, либо через 1000 секунд; приближается к костру с линейной скоростью — [PEAK Wiki: Fog](https://peak.wiki.gg/wiki/Fog)
- Около 15 минут на первом биоме (Shore); на самой лёгкой сложности Tenderfoot тумана нет — [Gamerant](https://gamerant.com/peak-fog-rises-explained-deal-what-happens/)
- Туман останавливается перед незажжённым костром; зажигание костра возобновляет его движение — [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3535770475)

**Content Warning [СООБЩЕСТВО]**
- Квота просмотров на трёхдневном цикле; провал завершает забег — [Wikipedia: Content Warning](https://en.wikipedia.org/wiki/Content_Warning)
- Таблица квот по сообществу: от 3 тыс. просмотров (квота 1) до 2,5 млн (квота 21) — [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3246837810)
- Редкие монстры чаще на поздних квотах (пример — Flicker), но встречаются и в день 1 — [Content Warning Wiki: Flicker](https://content-warning.fandom.com/wiki/CW-012:_Flicker)

### Inferences
- Общий шаблон жанра «друзья-хоррор»: давление = детерминированная кривая (время/уровень/квота) + случайность + ресурс, расходуемый самими игроками. Обратной связи «команде слишком тяжело → ослабить» нет; провал забега — часть веселья. Адаптивный директор в такой игре — отличие от жанровой нормы, и его надо вводить осторожно.
- Phasmophobia — прямой пример проблемы усреднения: средний рассудок позволяет одному игроку в фургоне «поднимать» среднее, а Banshee показывает альтернативу — метрика по одной цели.
- Механика тумана в PEAK и вечерних кривых Lethal Company — «мягкий таймер», объяснённый вымыслом мира; это самый дешёвый способ эскалации без ощущения нечестности.
- Мгновенный респавн в финале R.E.P.O. — пример смены правил игры именно в момент близости к победе.

### Gaps
- Точные формулы Lethal Company (число врагов за волну, расписание волн в часах, значения maxPower по лунам, формула квоты) не извлечены: вики недоступна (403/402). [ПО ПАМЯТИ]: квота растёт примерно квадратично от номера выполненной квоты со случайным множителем — не проверено.
- Ванильные значения R.E.P.O. (число врагов по тирам на каждый уровень) не найдены; известны лишь перечень параметров и отрывочные утверждения гайдов.
- По Phasmophobia не извлечены интервалы проверок, шанс охоты за проверку, кулдауны и длительности.
- По Content Warning нет надёжного описания расписания спавна монстров по дням.

## 4. Дизайны «ближе к победе → сложнее» и свежие публикации (2025–2026)

### Takeaway
Эскалация по близости к победе широко применяется, но почти всегда как явное и объяснённое вымыслом правило (финальная эвакуация, тревога, туман), а не как скрытая подстройка. Публикаций 2025–2026 годов именно о механике «измерять близость к победе и повышать сложность ради вовлечённости» я не нашёл.

### Cited Findings
- R.E.P.O.: завершение последней эвакуации включает финальную фазу — звуковые пузыри грузовика и респавн монстров за 1 с — [R.E.P.O. Wiki: Final Extraction](https://repo-2025horror.fandom.com/wiki/Final_Extraction); [Item Level Gaming](https://itemlevel.net/r-e-p-o-spawning-vision-noise-detection-explained/)
- R.E.P.O.: больше требуемых эвакуаций — больше монстров на уровне — [Dot Esports](https://dotesports.com/indies/news/all-maps-in-r-e-p-o)
- GTFO: тревоги спавнят орды, пока не деактивированы или не закончится экспедиция; стандартные отключаются прохождением биосканов; diminished — волны меньше и чаще; surge — до лимита спавна; error-тревоги идут до выполнения отдельной цели (например, команды в терминале) — [Steam guide: GTFO Alarms and Scans](https://steamcommunity.com/sharedfiles/filedetails/?id=3298765805); [GTFO Wiki: Horde](https://gtfo.wiki.gg/wiki/Horde)
- PEAK: туман запускается достижением высоты/дистанции (то есть прогрессом) или таймером — [PEAK Wiki: Fog](https://peak.wiki.gg/wiki/Fog)
- Lethal Company: кривые спавна резко растут к концу дня — чем дольше команда остаётся добирать лут, тем опаснее — [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/)
- Risk of Rain 2: каждый пройденный этап ×1.15 к сложности — [RoR2 Wiki: Difficulty](https://riskofrain2.fandom.com/wiki/Difficulty)
- Vermintide 2 (неофициальный гайд): директор может эскалировать, когда команда справляется хорошо — [ludo.guide](https://www.ludo.guide/guide/warhammer-vermintide-2/mastering-the-director-system-enemy-spawns-and-pacing)
- Darktide (по прессе): после того как команда показала, что справляется с боссом, директор может подмешать его к орде — [PC Gamer](https://www.pcgamer.com/uk/hands-on-warhammer-40k-darktide-absolutely-rules)
- Статья мая 2025 года (мнение, не исследование): rubber-banding подрывает доверие — игрок чувствует, что его действия не важны — [Wayline: Beyond Rubberbanding](https://www.wayline.io/blog/dynamic-difficulty-adjustment-beyond-rubberbanding)

### Inferences
- Существующие реализации «ближе к победе → сложнее» — это почти всегда событие-триггер, совершённое самими игроками (нажали кнопку эвакуации, запустили скан), а не непрерывная скрытая функция от прогресса. Игрок сам выбирает момент эскалации и видит причинно-следственную связь.
- Жадность как регулятор: в Lethal Company и R.E.P.O. рост риска привязан к решению «остаться ещё / взять ещё», то есть сложность повышает сам игрок. Это честнее скрытого множителя и даёт ту же кривую напряжения.

### Gaps
- Не найдено публикаций 2025–2026 годов (статей, постмортемов, докладов) о явной метрике «win proximity» с наращиванием сложности ради вовлечённости. Отсутствие результата может объясняться ограниченностью поиска (2 запроса, только англоязычные), а не отсутствием таких материалов.
- Deep Rock Galactic (рой при эвакуации) и связь «ценность несомого лута → агрессия врагов» в конкретных играх не подтверждены источниками в этой сессии.
- Эмпирических данных (телеметрия, A/B) о влиянии такой эскалации на удержание не найдено.

## 5. Подводные камни и лучшие практики

### Takeaway
Главный риск — заметность: когда игрок понимает, что игра наказывает за хорошую игру, он теряет ощущение, что его действия важны. Проверенные первичными источниками приёмы — менять темп, а не характеристики; вмешиваться «за кулисами»; не вмешиваться одинаково; не усиливать врагов из-за смертей игрока.

### Cited Findings
- Booth: менять частоту (темп), а не амплитуду (сложность) — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Booth: агрегировать по максимуму интенсивности из 4 игроков, а не по среднему — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Booth: ключевые события (боссы) не подчинять адаптивному темпу — без них общий темп ломается — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Hamlet: реактивные правки (точность/урон врага в бою) рискуют быть замеченными; проактивные («за сценой») незаметнее, но могут вызвать спираль коррекций; одинаковые вмешательства распознаются игроком — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)
- Alien: Isolation: разблокировка поведения врага никогда не зависит от смертей игрока, иначе преимущество выглядит нечестным и необъяснимым; режиссёр знает позицию игрока, но враг обязан найти его сам — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- DDA работает лучше всего, когда невидима; очевидность rubber-banding и то, что ИИ «не следует тем же правилам», делают её нечестной в глазах игрока — [Game Developer: More Than Meets the Eye](https://www.gamedeveloper.com/design/more-than-meets-the-eye-the-secrets-of-dynamic-difficulty-adjustment)
- Подстройку следует применять умеренно, чтобы избежать «эффекта резинки» — [Wikipedia: Dynamic game difficulty balancing](https://en.wikipedia.org/wiki/Dynamic_game_difficulty_balancing)
- Игроки Darktide жалуются на «перепады настроения» директора — непредсказуемая амплитуда воспринимается как несправедливость — [Fatshark forums](https://forums.fatsharkgames.com/t/ai-director-sucks-now/88987)
- RE4 (фанатский реверс): ранг ограничен снизу и сверху в зависимости от выбранной сложности — пример ограниченного диапазона — [Steam discussion](https://steamcommunity.com/app/2050650/discussions/0/3781372783232223649/)
- Phasmophobia: среднее по живым игрокам против метрики по одной цели (Banshee) — [Phasmophobia Wiki: Hunt](https://phasmophobia.fandom.com/wiki/Hunt); [Ginx](https://www.ginx.tv/en/ghost-hunt-sanity-thresholds)

### Inferences
- Кооп-специфика, вытекающая из источников:
  - Среднее по команде скрывает перегруженного игрока и позволяет «читерить» метрику (один сидит в безопасности). Max (L4D) защищает слабейшего, но даёт сильной тройке «протащить» новичка без давления. Практичный вариант — считать давление по подгруппам.
  - Разделившаяся группа: один глобальный уровень напряжения некорректен. Нужна кластеризация по расстоянию и отдельный локальный счётчик на кластер, при общем глобальном бюджете.
  - Мёртвые/наблюдающие игроки: исключать из метрики (как в Phasmophobia), но учитывать сам факт смерти как сигнал перегруза.
- «Наказание за хорошую игру» снимается, если эскалация идёт вместе с ростом награды (больше лута → больше риск → больше выплата) и запускается решением игрока, а не скрытой формулой.
- Скрытое повышение характеристик врагов (HP, урон) игроки обнаруживают по числу ударов до убийства; изменения темпа, состава и точек появления обнаружить намного труднее.

### Gaps
- Нет найденных эмпирических исследований восприятия DDA именно в 4-местном коопе.
- Нет данных, насколько сообщества Lethal Company/R.E.P.O. терпимы к скрытой подстройке; датамайнеры и мододелы в этом жанре вскрывают формулы быстро (судя по объёму документации модов), поэтому «спрятать» систему, вероятно, не получится — это вывод, а не факт.

## 6. Рекомендуемый дизайн директора для коопа на 4 игроков

### Takeaway
[ПРЕДЛОЖЕНИЕ] Двухконтурный директор: медленный разомкнутый контур «ставки» (растёт от прогресса и несомого лута, объяснён вымыслом) задаёт бюджет угрозы, а быстрый контур «напряжения» в духе L4D/Alien: Isolation решает, когда этот бюджет тратить и когда давать передышку. Весь раздел — мой дизайн, собранный из приёмов, подтверждённых в разделах 1–5; числа — стартовые значения для настройки, а не данные источников.

### Cited Findings
(Основания из источников, на которые опирается предложение.)
- Max-агрегация интенсивности, запрет затухания в бою, четыре фазы с длительностями 3–5 с и 30–45 с, выход из Relax по продвижению, боссы вне адаптации — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Спавн вне видимости, выбор «впереди/позади» по flow distance, интервалы с рандомизацией (моб 90–180 с), рост размера моба со временем — [Booth 2009](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- Напряжение от близости/видимости монстра, отвод монстра на пике, подсказка области вместо точной позиции — [Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- Бюджет мощности и веса `rarity × кривая(t) × falloff` — [LethalQuantities](https://thunderstore.io/c/lethal-company/p/BananaPuncher714/LethalQuantities/)
- Множитель за пройденный этап (1.15^n) и поправка на число игроков (0.7 + 0.3 × N) — [RoR2 Wiki: Difficulty](https://riskofrain2.fandom.com/wiki/Difficulty)
- Финальная фаза со звуковой приманкой и быстрым респавном — [R.E.P.O. Wiki: Final Extraction](https://repo-2025horror.fandom.com/wiki/Final_Extraction)
- Проактивные правки «за сценой», вариативность вмешательств — [Hamlet](https://users.cs.northwestern.edu/~hunicke/pubs/Hamlet.pdf)

### Inferences

Всё ниже — **[ПРЕДЛОЖЕНИЕ]**.

**6.1. Входы**

| Вход | На кого | Как считается | Зачем |
|---|---|---|---|
| Урон, нокдаун, захват | игрок | событие → прирост stress | боевой стресс (L4D) |
| Близость и видимость монстра, погоня | игрок | непрерывный прирост stress | хоррор-стресс (Alien) |
| Смерть товарища рядом | игрок | событие, прирост по расстоянию | паника |
| Шум/голос (громкость микрофона, бег, падение лута) | игрок → точка на карте | «звуковые пузыри» | приманка, а не множитель сложности |
| Ценность несомого лута | кластер | сумма по игрокам кластера / цель | ставка |
| Прогресс % | команда | сдано / квота, выполнено целей / всего | ставка |
| Время миссии | команда | t / T_soft | мягкий таймер |
| Здоровье, расходники, число живых | команда | нормировано 0..1 | запас прочности |
| Разброс группы | команда | кластеризация по путевому расстоянию | локальные счётчики |

**6.2. Две величины**

```
// Быстрый контур: стресс игрока, 0..1
stress[p] += K_DMG*dmg_frac + K_DOWN*downed + K_GRAB*grabbed
           + (K_NEAR*near(p) + K_SEEN*sees_monster(p) + K_CHASE*chased(p)) * dt
           + K_ALLY_DEATH / max(dist_to_dead_ally, D_MIN)
if not threatened(p): stress[p] -= DECAY * dt          // в бою/погоне не затухает
stress[p] = clamp01(stress[p])

cluster_tension[c] = max(stress[p] for p in c)          // max внутри кластера
team_tension       = max(cluster_tension)               // для глобальных событий

// Медленный контур: ставка, 0..1 — «насколько близка победа»
stakes = clamp01( W_PROG * progress
                + W_LOOT * carried_value / quota_remaining_or_target
                + W_TIME * smoothstep(t / T_soft) )

// Запас прочности, 0..1
reserve = avg_health * alive_frac * (0.5 + 0.5*consumables_frac)

// Бюджет угрозы — ограниченный диапазон
budget_max = BASE_BUDGET * (0.7 + 0.3*player_count) * level_mult
           * lerp(STAKES_MIN_MULT, STAKES_MAX_MULT, stakes)     // напр. 0.8 .. 1.6
```

Важно: `stakes` поднимает **бюджет и частоту пиков**, но не HP и не урон врагов. `reserve` используется только для смягчения (удлинить Relax), никогда — как повод усилить врага.

**6.3. Машина состояний (на кластер; глобальные события — по team_tension)**

```
enum Phase { BUILD_UP, SUSTAIN_PEAK, PEAK_FADE, RELAX, FINALE }

BUILD_UP:
    spend_rate = lerp(RATE_MIN, RATE_MAX, stakes)       // ближе к победе — быстрее нарастание
    spawn_from_budget(cluster, spend_rate)
    if tension >= PEAK_HI: -> SUSTAIN_PEAK (timer = rand(3,5))
    if time_in_phase > BUILD_UP_MAX: force_event()      // гарантия, что пик случится

SUSTAIN_PEAK:
    spawn_from_budget(cluster, spend_rate)
    if timer expired: -> PEAK_FADE

PEAK_FADE:
    no_new_spawns(); active_monsters_may_finish()
    if tension < PEAK_LO: -> RELAX (timer = relax_time())
    if time_in_phase > FADE_MAX: retreat_monsters()     // отвод «за кулисы», как в Alien

RELAX:
    no_new_spawns(); ambient_only()                     // звуки, ложные тревоги — можно
    if timer expired or cluster_progress_since_enter > RELAX_MAX_PROGRESS: -> BUILD_UP

FINALE:                                                 // включается ЯВНЫМ действием игроков
    budget_max *= FINALE_MULT; respawn_delay = FINALE_RESPAWN
    lure_monsters_to(extraction_point)                  // звуковая приманка, не телепорт
    // адаптивные Relax отключены; длительность ограничена FINALE_MAX

relax_time():
    base = rand(RELAX_MIN, RELAX_MAX)                   // 30..45 с как у L4D
    return base * lerp(1.0, RELAX_STAKES_SHRINK, stakes)        // напр. до 0.6 при stakes = 1
                * (reserve < RESERVE_LOW ? RELAX_MERCY : 1.0)   // напр. 1.5
```

**6.4. Выходы**

```
spawn_from_budget(cluster, rate):
    if next_spawn_time > now: return
    free = budget_max - sum(power of alive monsters)
    candidates = [e for e in roster if e.power <= free and count[e] < e.max_count
                                    and e.min_stakes <= stakes]         // опасные типы — позже
    w[e] = e.rarity * e.curve(stakes) * e.falloff(count[e])
    e = weighted_random(candidates, w)
    spot = pick_spawn(cluster, e)        // вне видимости всех игроков, по путевому расстоянию
    spawn(e, spot); next_spawn_time = now + rand(e.interval_min, e.interval_max) / rate

pick_spawn(cluster, e):
    areas = areas_near(cluster) - visible_to_any_player - within(MIN_SPAWN_DIST)
    prefer: позади группы (для «догоняющих»), впереди (для медленных/засадных),
            между группой и точкой эвакуации (при высокой stakes)
```

Каналы воздействия в порядке предпочтения (от наименее заметного):
1. Интервалы между спавнами и длительность Relax (темп).
2. Состав: какие типы доступны при данной `stakes`.
3. Место появления и направление патруля (подсказка области поиска вместо точной позиции игрока).
4. События среды: отключение света, закрытие дверей, ложные звуки, тревога.
5. Запрещено: скрытые множители HP/урона/скорости врагов; телепорт врага к игроку; знание точной позиции.

**6.5. Привязка «ближе к победе → сложнее» к вымыслу**
- Несомый лут шумит/светится/пахнет: чем ценнее груз, тем больше радиус его «звукового пузыря». Игрок видит причину и может ею управлять (оставить груз, разделить, нести по очереди).
- Каждая сданная порция квоты запускает видимое событие («объект заметил пропажу»): открывается новый тип врага, двери перекрываются.
- Финал запускается кнопкой/действием игроков и объявляется (сирена, отсчёт).
- Награда растёт вместе с риском (множитель за лут, вынесенный в финале).

**6.6. Кооп-специфика**
- Кластеризация: игроки ближе `CLUSTER_DIST` по путевому расстоянию — один кластер; у каждого кластера своя фаза; бюджет делится пропорционально `stakes` кластера (кто несёт лут, тот и получает внимание), с нижней границей на кластер.
- Одиночка: кластер из одного игрока получает ограничение `SOLO_BUDGET_CAP` и запрет на «захватывающие» типы врагов, если рядом нет никого, кто мог бы спасти. Разделение остаётся рискованным, но не гарантированной смертью.
- Мёртвые игроки исключаются из метрик; каждая смерть добавляет к `RELAX_MERCY` и понижает `budget_max` через `player_count`.
- Игрок в безопасной зоне (база/фургон) не входит в max-агрегацию, но и не снижает её.

**6.7. Настраиваемые параметры (стартовые значения — предположения для плейтестов)**

| Параметр | Старт | Смысл |
|---|---|---|
| PEAK_HI / PEAK_LO | 0.8 / 0.5 | гистерезис пика |
| SUSTAIN_PEAK | 3–5 с | как у L4D |
| RELAX_MIN / RELAX_MAX | 30 / 45 с | как у L4D |
| RELAX_STAKES_SHRINK | 0.6 | сжатие отдыха при stakes = 1 |
| RELAX_MERCY | 1.5 | удлинение при reserve < 0.3 |
| BUILD_UP_MAX | 150 с | принудительное событие, если пик не наступил |
| DECAY | 0.03/с | полное затухание примерно за 30 с |
| STAKES_MIN_MULT / STAKES_MAX_MULT | 0.8 / 1.6 | диапазон бюджета; жёстко ограничен |
| W_PROG / W_LOOT / W_TIME | 0.4 / 0.4 / 0.2 | веса ставки |
| FINALE_MULT / FINALE_RESPAWN / FINALE_MAX | 1.5 / 5 с / 120 с | финальная фаза |
| CLUSTER_DIST | 25 м по пути | граница кластера |
| MIN_SPAWN_DIST | 15 м | не спавнить вплотную |

**6.8. Правила безопасности и отладка**
- Монотонность по вине игрока: `stakes` растёт только от действий игроков и времени; не снижать её скрыто при неудачах. Смягчение идёт только через темп (Relax), чтобы не возникало «проигрывай, чтобы стало легче».
- Никаких усилений, привязанных к смертям или безупречной игре; только к прогрессу и грузу.
- Детерминированный seed и журнал решений директора (фаза, tension, stakes, бюджет, причина каждого спавна) — для плейтестов и воспроизведения жалоб.
- Отладочный оверлей с графиком tension/stakes по времени; целевая форма — 3–5 пиков за сессию с возрастающей высотой и финальным максимумом.
- Все пороги — в данных (ScriptableObject/JSON), а не в коде; отдельные пресеты на уровень сложности, задающие границы диапазона.
- В сетевой игре директор работает только на хосте/сервере; клиентам уходят результаты (спавны, события), но не внутренние величины.

### Gaps
- Все числа в 6.7 не взяты из источников (кроме 3–5 с и 30–45 с из слайдов Booth) и требуют плейтестов.
- Не проверено, как игроки жанра воспринимают передышки, управляемые директором: в Lethal Company и R.E.P.O. их, по найденным данным, нет, и «безжалостность» может быть частью привлекательности. Стоит сделать силу адаптации (`RELAX_MERCY`, диапазон бюджета) настройкой и сравнить вариант с адаптацией против чисто разомкнутой кривой.
- Использование громкости микрофона как входа: источники подтверждают реакцию врагов на шум в R.E.P.O. и на голос у Yokai в Phasmophobia, но конкретных формул не найдено.
