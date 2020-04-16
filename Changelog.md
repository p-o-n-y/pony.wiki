This changelog is mostly useful for plugin developers, but still can be used by developers interacting directly with the library sourse code. For more detailed information about changes, see commit history.
Features in the changelog are usually mentioned when they are considered to be working, though they still can have bug fixes, updates or changes.  
Commits are mentioned in reverse chronological order.





# 13 Apr 2020

### [4dac39b](https://github.com/p-o-n-y/pony/commit/4dac39b04d2005a2c2fb4d4706dea911edf55ec1)

Fixed a bug with failing to parse initialisation strings containing "}{"

# 6 Apr 2020

### [49dded0](https://github.com/p-o-n-y/pony/commit/49dded01f4cd7ef57367a5f97ae5a6ca45aeb22f)

Fixed pony_linal_mat2quat() (attitude matrix to quaternion conversion) function



# 5 Apr 2020

### [fd83842](https://github.com/p-o-n-y/pony/commit/fd83842e9b227c086327b1c62eea9c553be10700)

Added pony_linal_rpy2mat() (roll-pitch-yaw to attitude matrix conversion) and pony_linal_mat2rpy() (attitude matrix to roll-pitch-yaw conversion) functions

### [529b1e7](https://github.com/p-o-n-y/pony/commit/529b1e724ae9265c56451d2f95ecbc6c1fc01a11)

Added pony_linal_quat2mat() (attitude quaternion to matrix conversion) function

### [e537972](https://github.com/p-o-n-y/pony/commit/e5379726211baddc76cf19f61f0df589133343da)

Added pony_linal_mat2quat() (attitude matrix to quaternion conversion) function



# 4 Apr 2020

### [c93711f](https://github.com/p-o-n-y/pony/commit/c93711fb2f4728ba636578fccb785c0d97f42995)

Slightly optimized pony_linal_kalman_update() function for sparse matrices

### [eaa0f14](https://github.com/p-o-n-y/pony/commit/eaa0f145f3b54ebe209ce5b588d099ff5003824d)

Slightly optimized pony_linal_kalman_update() function



# 4 Mar 2020

### [62577af](https://github.com/p-o-n-y/pony/commit/62577af4f20e381cbc403731a8b2613369a52600)

Added pony_linal_mmul1T() (matrix multiplication with the first argument transposed) function



# 28 Feb 2020

### [2e12c05](https://github.com/p-o-n-y/pony/commit/2e12c05debbe03e7ad42fbc93cebe9d0835f2842)

Added t (time of the last measurement) to pony_imu

Added pony_linal_qmul() (quaternion multiplication) function



# 18 Feb 2020

### [f9d536c](https://github.com/p-o-n-y/pony/commit/f9d536c1ce7a9f61d8e5af74637abb79cf73cd9d)

Version increment - pony_bus_version is 4.

pony_bus renamed to pony_struct, pony is now a pointer to pony_struct (technocally, pony_bus is now an instance of pony_struct, and pony is pointing to pony_bus. However, pony_bus is not accessible outside of the library). This was done in order to allow processing multiple instances of pony_struct.

In your projects, change pony.[...] to pony->[...]



# 30 Jan 2020

### [e0b73f5](https://github.com/p-o-n-y/pony/commit/e0b73f5af3f5da920a4ff63c67e79b423ed8c009)

Added W[3] (angular velocity of the local level reference frame), W_valid (validity flag of W), g[3] (current gravity acceleration vector) and g_valid (validity flag of g) to pony_imu

Removed fg4 from pony_imu_const



# 29 Jan 2020

### [4a24979](https://github.com/p-o-n-y/pony/commit/4a24979b59aeb9dbf144029690311b048eaa16e9)

Scheduled pluging are now also called during initialisation

Not all the mechanics mentioned in [8b668fa](https://github.com/p-o-n-y/pony/wiki/Changelog#8b668fa) and [367319a](https://github.com/p-o-n-y/pony/wiki/Changelog#367319a) have been fixed yet

### [999ecee](https://github.com/p-o-n-y/pony/commit/999ecee35acaa33afbd4493a3b9b4ac97b707f45)

Added rad2deg (180/pi) to pony_imu_const

In pony_imu_const increased precision of pi to quad



# 27 Jan 2020

### [300d405](https://github.com/p-o-n-y/pony/commit/300d4059fb6b2917b529451202f309749fadab09)

Added x_cov (coordinate RMS deviation estimate) and v_cov (velocity RMS deviation estimate) to pony_sol



# 23 Jan 2020

### [6a80209](https://github.com/p-o-n-y/pony/commit/6a80209d739c85aedd08142427f86d67c1075958)

Added pony_linal_vnorm() and pony_linal_cross3x1() functions



# 22 Jan 2020

### [367319a](https://github.com/p-o-n-y/pony/commit/367319a035d774b80c52f17ac45c78545301d05e)

Added pony_reschedule_plugin(), pony_suspend_plugin(), and pony_resume_plugin() functions. They technically work, but have some unobvious/unintended mechanics, which are being fixed. A wiki page will be linked soon



# 21 Jan 2020

### [8b668fa](https://github.com/p-o-n-y/pony/commit/8b668fa565e06d6bea11d76dc732ecb8265d01c2)

Added pony_plugin structure, plugins are now of type pony_plugin. This did not influence the host side, unless pony.core.plugins is accessed directly.

Added pony_remove_plugin(), pony_replace_plugin() and pony_schedule_plugin() functions. They technically work, but have some unobvious/unintended mechanics, which are being fixed (except for pony_replace_plugin(), which works perfectly fine). A wiki page will be linked soon



# 20 Jan 2020

### [4c87ca7](https://github.com/p-o-n-y/pony/commit/4c87ca7ae8a2a9cf0109f1a662c4710994f2285b)

Added pony_gnss_const structure to pony_bus. pony_gps_const, pony_glo_const, pony_gal_const and pony_bds_const instances are now members only in pony_gnss_const structure, and pi, c,	sec_in_w and sec_in_d have been moved out of them to pony_gnss_const.

Added pony_time_days_between_dates() function



# 17 Jan 2020

### [eba020d](https://github.com/p-o-n-y/pony/commit/eba020ddac0e3e7f6873f3054b20a468450458e5)

Added pony_imu_const (inertial navigation constants) structure (see structure contents in [code](https://github.com/p-o-n-y/pony/blob/eba020ddac0e3e7f6873f3054b20a468450458e5/pony.h#L47-L58))



# 15 Jan 2020

### [d63d778](https://github.com/p-o-n-y/pony/commit/d63d77843c15498c40b1659c65e0dfa1243fc149)

Version increment - pony_bus_version is 3.

Added pony_locate_token() function (more detailed information here will be available later)



# 13 Jan 2020

### [b22a02c](https://github.com/p-o-n-y/pony/commit/b22a02c2c05fab790a45f20246a17bf621833306)

Added current_plugin_id (index of the plugin currently being executed in the plugin list) to pony_core



# 19 Dec 2019

### [5baff31](https://github.com/p-o-n-y/pony/commit/5baff318a06f70ab9265b4ff1ffcc9fc5e517ddb)

Beidou is now functional like gps, glonass and galileo



# 29 Nov 2019

### [e81e758](https://github.com/p-o-n-y/pony/commit/e81e75820b4e4b2fee6c8f865a93d81ddf9e8fa7)

Galileo is now functional like gps and glonass



# 27 Nov 2019

### [bad5977](https://github.com/p-o-n-y/pony/commit/bad5977e73c9389e520d2c4577903fb84f49c5e8)

Fixed a memory leak in cases when realloc() returns NULL in pony_add_plugin



# 19 Nov 2019

### [a8d3b39](https://github.com/p-o-n-y/pony/commit/a8d3b391e0790acbbcccbe813aeb1e9c1f108484)

Multithreaded applications are now possible (see [Multithreaded applications](https://github.com/p-o-n-y/pony/wiki/Multithreaded-applications))

### [e865a8d](https://github.com/p-o-n-y/pony/commit/e865a8df7ab5456525f6c971a7c20efb953ce77f)

Added ant_pos_tol (antenna position tolerance) and leap_sec_def (default leap seconds) to pony_gnss_settings



# 25 Oct 2019

### [e24e0c5](https://github.com/p-o-n-y/pony/commit/e24e0c511a6508e361099e3e6feae94d40a5aae0)

Fixed dt_valid (clock error validity flag) in pony_sol from being double to being char



# 1 Sep 2019

### [edc4976](https://github.com/p-o-n-y/pony/commit/edc497626a62a0b4c2cc24ae024449f8e6bf5d70)

Added ant_pos (antenna position) to pony_gnss_settings

Added pony_linal_mmul2T() (matrix multiplication with the second argument transposed) function



# 31 Aug 2019

### [c409fbf](https://github.com/p-o-n-y/pony/commit/c409fbf1eb9a39e24c30454607c2382a98bea142)

Fixed leap_sec and leap_sec_valid in pony_gnss being uninitialized



# 28 Aug 2019

### [1b328c8](https://github.com/p-o-n-y/pony/commit/1b328c8c4db95a741fe7ab6c7c246cbcf54b201f)

Glonass is now functional like gps, ignore "(not supported yet)"



# 26 Aug 2019 

### [140b7ac](https://github.com/p-o-n-y/pony/commit/140b7ac14a87fd43d185cad4b7773cb8312b2de9)

Added pony_glo_const (glonass constants) structure (see structure contents in [code](https://github.com/p-o-n-y/pony/blob/140b7ac14a87fd43d185cad4b7773cb8312b2de9/pony.h#L104-L116))



# 25 Aug 2019

### [c1b18a0](https://github.com/p-o-n-y/pony/commit/c1b18a07a583254b2ddf19977df9e0c6008da2e7)
	
Variables leap_sec and leap_sec_valid, previously existing in both pony_gnss_gps and pony_gnss_glo, were moved to pony_gnss (are now shared, so only one of each now exists) (glonass is still not fully supported)



# 24 Aug 2019

### [69e6bb0](https://github.com/p-o-n-y/pony/commit/69e6bb0ff8d4dc4f8d3630a7ff4fd2c4b93da4e8)

Version increment - pony_bus_version is 2.



# 19 Aug 2019

### [07966e0](https://github.com/p-o-n-y/pony/commit/07966e08a9849d8b081586f01975043e6042f290)

Added pony_linal_mmul() (matrix multiplication) and pony_linal_uuT() (square (with transposition) of upper-triangular matrix) functions



# 17 Aug 2019

### [25ae72a](https://github.com/p-o-n-y/pony/commit/25ae72a1b9dcee61b419149c98dd985f819e525f)

Fixed upper-triangular matrix multiplication, changed name from pony_linal_u_mul_v to pony_linal_u_mul



# 15 Aug 2019

### [9e30cff](https://github.com/p-o-n-y/pony/commit/9e30cff1bbee029efde4b4ebf5c565ddf260876e)

Added pony_linal_u_inv() (upper-triangular matrix inversion) function

### [5e1f42c](https://github.com/p-o-n-y/pony/commit/5e1f42cfca12e7e569f1d91a0a30faa5298be4aa)

Singular matrices are now allowed in pony_linal_chol()



# 12 Aug 2019

### [76db9de](https://github.com/p-o-n-y/pony/commit/76db9de2b8f1cf82c7d675922b639370311912c8)

Added pony_linal_chol() (upper-triangular Cholesky factorization) function

Added code_sigma (pseudorange measurement rmsdev (sigma), meters) and phase_sigma (carrier phase measurement rmsdev (sigma), cycles) to pony_gnss_settings 

### [c6422c6](https://github.com/p-o-n-y/pony/commit/c6422c6565137027dbb8805284d18fe19e3a565e)

Linear algebra functions are now accessible without #define PONY_LINAL

### [78ed6df](https://github.com/p-o-n-y/pony/commit/78ed6df685e9df17efda88724e6610e91ee71932)

Discontinuous enumeration of gnss modules is now possible

settings_cfg is renamed to cfg_settings in pony_gnss



# 10 Aug 2019

### [64b7660](https://github.com/p-o-n-y/pony/commit/64b76600960418da56cf52ee19a2ea85e60ff8c9)

Added e2 (Earth ellipsoid first eccentricity squared), F1, L1 (nominal frequency and wavelength for L1 signal) and F2, L2 (nominal frequency and wavelength for L2 signal) to pony_gps_const



# 25 Jul 2019

### [1d0f768](https://github.com/p-o-n-y/pony/commit/1d0f76874daeeb3b626a71edcc493ca18b5595f3)

Version increment - pony_bus_version is 1.

Having multiple gnss modules is now supported.



# 23 Jul 2019

### [7fe8de3](https://github.com/p-o-n-y/pony/commit/7fe8de3995ac83ea5c2d560b8177ef90ae839a5d)

Major update

Contents of pony have been almost completely overhauled (though same ideas apply), so rearrange access to the bus. Also the core functions are now structure members, so calls to them are also different. Built-in configuration entries parsing functions (more specifically, the ones used in plugins) have been removed, so now you can define your own (However, an analoge for them has been reintroduced in [d63d778](https://github.com/p-o-n-y/pony/wiki/Changelog#d63d778) (15 Jan 2020)). 
Certain [linear algebra functions](https://github.com/p-o-n-y/pony/blob/7fe8de3995ac83ea5c2d560b8177ef90ae839a5d/pony.h#L214-L224) are now available, #define PONY_LINAL to use them in this version (#define PONY_LINAL is removed in [c6422c6](https://github.com/p-o-n-y/pony/wiki/Changelog#c6422c6) (12 Aug 2019), functions are accessible without this definition).



# 16 Jul 2019

### [6d5d902](https://github.com/p-o-n-y/pony/commit/6d5d9026f76096829895df8d2ba00c0d0a386332)

First usable version of pony