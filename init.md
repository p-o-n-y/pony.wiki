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


	pony_locatecfggroup("", pony.cfg, pony.cfglength, &pony.bus.cfg, &pony.bus.cfglength);


	if (pony_locatecfggroup("imu:", pony.cfg, pony.cfglength, &groupptr, &grouplen))
	{
		if ((pony.bus.imu = (pony_imu*)calloc(sizeof(pony_imu), 1)) == NULL)
		{
			return 0;
		}
		pony.bus.imu->cfg = groupptr;
		pony.bus.imu->cfglength = grouplen;

		if (!(
			   pony_setDASize(&(pony.bus.imu->f), 3)
			&& pony_setDASize(&(pony.bus.imu->q), 4)
			&& pony_setDASize(&(pony.bus.imu->w), 3)
		   ))
		{
			return 0;
		}

		double fs;

		if (pony_extract_double(pony.bus.imu->cfg, pony.bus.imu->cfglength, "fs = ", &fs))
		{
			pony.bus.imu->dt.val = 1 / fs;
		}
		else
		{
			pony.bus.imu->dt.val = 1;
		}

	}

	if (pony_locatecfggroup("gnss:", pony.cfg, pony.cfglength, &groupptr, &grouplen))
	{
		if ((pony.bus.gnss = (pony_gnss*)calloc(sizeof(pony_gnss), 1)) == NULL)
		{
			return 0;
		}
		pony.bus.gnss->cfg = groupptr;
		pony.bus.gnss->cfglength = grouplen;


		pony_locatecfggroup("", pony.bus.gnss->cfg, pony.bus.gnss->cfglength, &(pony.bus.gnss->wcfg), &(pony.bus.gnss->wcfglength));

		if (pony_locatecfggroup("gps:", pony.bus.gnss->cfg, pony.bus.gnss->cfglength, &groupptr, &grouplen))
		{
			if ((pony.bus.gnss->gps = (pony_gnss_gps*)calloc(sizeof(pony_gnss_gps), 1)) == NULL)
			{
				return 0;
			}
			pony.bus.gnss->gps->cfg = groupptr;
			pony.bus.gnss->gps->cfglength = grouplen;

			pony.bus.gnss->gps->max_sat_num = gps_max_sat_number;
			if ((pony.bus.gnss->gps->sat = (pony_gnss_sat*)calloc(sizeof(pony_gnss_sat), pony.bus.gnss->gps->max_sat_num)) == NULL)
			{
				return 0;
			}
			for (i = 0; i < pony.bus.gnss->gps->max_sat_num; i++)
				pony.bus.gnss->gps->sat[i].obs = NULL;
			pony.bus.gnss->gps->max_eph_count = gps_max_eph_count;
			for (i = 0; i < pony.bus.gnss->gps->max_sat_num; i++)
			{
				if ((pony.bus.gnss->gps->sat[i].eph = (double *)calloc(sizeof(double), pony.bus.gnss->gps->max_eph_count)) == NULL)
				{
					return 0;
				}
			}

			if (!(
				   pony_setDASize(&(pony.bus.gnss->gps->iono_a), 4)
				&& pony_setDASize(&(pony.bus.gnss->gps->iono_b), 4)
				&& pony_setDASize(&(pony.bus.gnss->gps->clock_corr), 3)
				))
			{
				return 0;
			}
		}

		if (pony_locatecfggroup("glo:", pony.bus.gnss->cfg, pony.bus.gnss->cfglength, &groupptr, &grouplen))
		{
			if ((pony.bus.gnss->glo = (pony_gnss_glo*)calloc(sizeof(pony_gnss_glo), 1)) == NULL)
			{
				return 0;
			}
			pony.bus.gnss->glo->cfg = groupptr;
			pony.bus.gnss->glo->cfglength = grouplen;

			pony.bus.gnss->glo->max_sat_num = glo_max_sat_number;
			if ((pony.bus.gnss->glo->sat = (pony_gnss_sat*)calloc(sizeof(pony_gnss_sat), pony.bus.gnss->glo->max_sat_num)) == NULL)
			{
				return 0;
			}
			for (i = 0; i < pony.bus.gnss->glo->max_sat_num; i++)
				pony.bus.gnss->glo->sat[i].obs = NULL;
			pony.bus.gnss->glo->max_eph_count = glo_max_eph_count;
			for (i = 0; i < pony.bus.gnss->glo->max_sat_num; i++)
			{
				if ((pony.bus.gnss->glo->sat[i].eph = (double *)calloc(sizeof(double), pony.bus.gnss->glo->max_eph_count)) == NULL)
				{
					return 0;
				}
			}

			if (!(
				   pony_setDASize(&(pony.bus.gnss->glo->iono_a), 4)
				&& pony_setDASize(&(pony.bus.gnss->glo->iono_b), 4)
				&& pony_setDASize(&(pony.bus.gnss->glo->clock_corr), 3)
				))
			{
				return 0;
			}
		}
	}


	pony.exitplnum = -1;

	return 1; // ïîêà åäèíèöà - óñïåøíîå çàâåðøåíèå
}
