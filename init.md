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


	if (pony_locatecfggroup("imu:", pony.cfg, pony.cfglength, &groupptr, &grouplen))
	{
		if ((pony.bus.imu = (pony_imu*)calloc(sizeof(pony_imu), 1)) == NULL)
		{
			return 0;
		}
		pony.bus.imu->cfg = groupptr;
		pony.bus.imu->cfglength = grouplen;
}