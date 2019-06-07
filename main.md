Стандартный вид функции main():


int main()
{

	if ((

		pony_add_plugin(плагин1)

		&& pony_add_plugin(плагин2)

		&& pony_add_plugin(плагин3)

		&& pony_add_plugin(плагин4)

		))

	{

		if (pony_init( "строка конфигурации" ));

		{

			while (pony_step());

		}

	}

	return 0;

}
