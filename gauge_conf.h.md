Here we describe more in detail the structure of the class GaugeConf and its member functions, implemented in `gauge_conf.cpp`.

***
`GaugeConf GConf(Ns,Nt)`

Instantiates a gauge configuration of dimensions given by $N_s$ and $N_t$. This dimensions are fixed in CMakeLists.txt

***
`void GaugeConf::initialization()` 

Intializes the gauge configuration with random U(1) variables. The configuration is stored in `c_matrix Conf`. This matrix has two indices `Conf[n][mu]`, the first one refers to the site coordinate in the volume, while the second is the spin coordinate, taking values 0 (time) and 1 (space).

***
`void GaugeConf::Compute_Plaquette01()`

Computes the plaquettes $U_{01}(\textbf{n})$. In two dimensions no other plaquette is defined. The plaquettes are stored in `c_vector Plaquette01`.

***
`void GaugeConf::Compute_Staple()`

Computes the staples $\Sigma_\mu(\textbf{n})$ and stores them in `c_matrix Staples`. **Important:** we use the following definition for the staple 

\Sigma_\mu(x) = \sum_{\nu\neq\mu} \left[ U_\nu(x) U_\mu(x+\hat{\nu}) U^*_\nu(x+\hat{\mu}) + U^*_\nu(x-\hat{\nu}) U_\mu(x-\hat{\nu}) U_\hat{\nu}(x+\hat{\mu}-\hat{\nu})\right]

Some references define the staple as the conjugate transpose of this.

***
`void GaugeConf::MeasureSp_HMC()`

Measures $S_p = \sum_{\textbf{n}} \textrm{Re}[U_{01}(\textbf{n})]$. This is latter used to determine the average plaquette value when dividing by the volume (check for instance void `HMC::HMC_algorithm()`)