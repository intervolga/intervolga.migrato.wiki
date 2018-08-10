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