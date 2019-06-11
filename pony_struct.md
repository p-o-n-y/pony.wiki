pony_struct - структура, имеющая один глобальный экземпляр - pony, который используется во всех функциях

typedef struct
{
	pony_bus bus;

	void(**plugins)(void);     //указатель на массив указателей на плагины
	int pluginsNum;            //количество плагинов

	char* cfg;                //общая строка конфигурации
	int cfglength;            //длина общей строки конфигурации

	int exitplnum;             //номер плагина, на котором завершается step
} pony_struct;