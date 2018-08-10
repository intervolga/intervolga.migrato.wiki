Если в проекте требуется мигрировать сущность, для которой написан DataManager-класс, то вовсе не обязательно разрабатывать с нуля полноценный класс. Можно обойтись экспресс-миграцией.

Требования:
1. Наличие класса наследника \Bitrix\Main\Entity\DataManager
2. ORM-сущность должна иметь **строковое поле XML_ID с уникальным идентификатором**

Ограничения:
1. Поля ReferenceField не мигрируются.
2. Поля ExpressionField не мигрируются.
3. Поля IntegerField с именеи ID не мигрируются.
4. Поля UserField не мигрируются.

Для миграции своей ORM-сущности необходимо
1. Создать класс наследник \Intervolga\Migrato\Data\BaseOrmData
2. Переопределить метод getEntityName (динамический). Метод должен возвращать строку с кодом сущности.
3. Переопределить метод configureOrm (динамический). Метод должен устанавливать модуль сущности ($this->setModule('...')) и указать полное имя ORM-класса ($this->setOrmEntityClass('...');)
4. Указать модулю миграций на существование новой сущности через событие OnMigratoDataBuildList. Обработчик должен вернуть массив с объектом разработанного класса.
5. Включить сущность в config.xml

Пример:
```php
class IblockSection extends \Intervolga\Migrato\Data\BaseOrmData
{
	public function getEntityName()
	{
		return "section";
	}
	public function configureOrm()
	{
		$this->setModule("iblock");
		$this->setOrmEntityClass("\Bitrix\Iblock\SectionTable");
	}
}

\Bitrix\Main\EventManager::getInstance()->addEventHandler(
	"intervolga.migrato",
	"OnMigratoDataBuildList",
	function ()
	{
		return array(
			\IblockSection::getInstance(),
		);
	}
);
```