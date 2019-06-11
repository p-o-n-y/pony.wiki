pony_struct - структура, имеющая один глобальный экземпляр - pony, который используется во всех функциях

typedef struct
{
	pony_bus bus;             //шина данных

	void(**plugins)(void);    //указатель на массив указателей на плагины

	int pluginsNum;           //количество плагинов

	char* cfg;                //общая строка конфигурации

	int cfglength;            //длина общей строки конфигурации

	int exitplnum;            //номер плагина, на котором bus.mode становится отрицательным

} pony_struct;


pony_bus - структура, описывающая шину данных

#define pony_bus_version число     //номер версии шины

typedef struct                 //шина

{

	int ver;                   // версия шины

	int mode;                  //значение bus.mode

	char* cfg;                //общая строка конфигурации

	int cfglength;            //длина общей строки конфигурации

} pony_bus;

