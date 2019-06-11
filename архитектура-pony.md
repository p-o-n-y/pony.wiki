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



#define pony_bus_version 0     //âåðñèÿ øèíû 

typedef struct                 //øèíà

{

	int ver;                   //âåðñèÿ øèíû, äëÿ èñïîëüçîâàíèÿ â runtime

	int mode;                  //ðåæèì ðàáîòû: 0 èíèöèàëèçàöèÿ, >0 ðàáîòà, <0 çàâåðøåíèå

	pony_imu* imu;

	pony_gnss* gnss;

	pony_data t;               //âðåìÿ

	char* cfg;                //êîíôèãóðàöèÿ

	int cfglength;            //äëèíà ñòðîêè êîíôèãóðàöèè

} pony_bus;