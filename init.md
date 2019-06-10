char pony_init(char* cfg)
{
	int i;
	int grouplen;
	char* groupptr;

	for (pony.cfglength = 0; cfg[pony.cfglength]; pony.cfglength++);

	if ((pony.cfg = (char *)malloc(sizeof(char) * (pony.cfglength + 1))) == NULL)
	{
		return 0;
	}
	for (i = 0; i < pony.cfglength; i++)
		pony.cfg[i] = cfg[i];
	pony.cfg[pony.cfglength] = '\0';


	pony_locatecfggroup("", pony.cfg, pony.cfglength, &pony.bus.cfg, &pony.bus.cfglength); // выделяет общую часть конфигурации.
 
        // инициализация подключаемых частей pony


	pony.exitplnum = -1;

	return 1; // ïîêà åäèíèöà - óñïåøíîå çàâåðøåíèå
}

Инициализация части pony состоит из двух частей: независящей от архитектуры pony и зависящей


Шаблон обязательной части:



	if (pony_locatecfggroup("название группы:", ссылка на подстроку конфигурации, длина подстроки конфигурации, &groupptr, &grouplen))
	{
		if ((подструктура на pony = (название типа структуры*)calloc(sizeof(название типа структуры), 1)) == NULL)
		{
			return 0; // прерывает imu в случае неудачи.
		}
		подструктура на pony->cfg = groupptr;
		подструктура на pony->cfglength = grouplen;
        }

Пример:

	if (pony_locatecfggroup("imu:", pony.cfg, pony.cfglength, &groupptr, &grouplen))
	{
		if ((pony.bus.imu = (pony_imu*)calloc(sizeof(pony_imu), 1)) == NULL)
		{
			return 0;
		}
		pony.bus.imu->cfg = groupptr;
		pony.bus.imu->cfglength = grouplen;
        }

После строки ``подструктура на pony->cfglength = grouplen;`` пишется часть, зависящая от структуры pony.

В нее могут входить собственные определения пользователя, а также обязаны входить выделения памяти указателям и проверка на успешность этого. При использовании ``setDASize`` нудно использовать конструкцию
if (!(
				   pony_setDASize(&(инициализируемый dataArray 1), 4)
				&& pony_setDASize(&(инициализируемый dataArray 2), 4)
				&& pony_setDASize(&(инициализируемый dataArray 3), 3)
				))
			{
				return 0;
			}