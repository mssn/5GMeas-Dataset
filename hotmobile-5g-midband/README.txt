############################################################################################
#   Datasets and source codes for HotMobile'27 (Demystifying Improper Mid-Band Use in 5G Networks)
#
############################################################################################

This README is used to introduce our datasets and source codes used by our HotMobile'27 work: 
“Demystifying Improper Mid-Band Use in 5G Networks”.

If you use our datasets and/or codes in your publication, please cite our HotMobile'27 paper, 
@inproceedings{liu2027midband,
  title={Demystifying Improper Mid-Band Use in 5G Networks},
  author={Liu, Yanbing and Li, Zecheng and Awasthi, Sujala and Li, Ziyu and Peng, Chunyi},
  booktitle={HotMobile'27},
  year={2027}
}


1) Dataset overview 

We conduct a large-scale measurement study of 5G mid-band across three major U.S. operators (AT&T, Verizon, and T-Mobile) in three test regions (A1–A3). A1 and A2 are a university campus and a residential area, respectively, in a small Midwestern U.S. city, while A3 is a university campus in a West Coast metropolitan area. Across these regions, AT&T and Verizon operate 5G in Non-Standalone (NSA) mode, while T-Mobile operates in Standalone (SA) mode. AT&T and T-Mobile deploy both 5G mid-band (n77 and n41, respectively) and low-band (n5 and n71, respectively), whereas Verizon deploys only 5G mid-band (n77). We conduct both walking and stationary experiments using the back-to-back comparison methodology. Each experiment consists of two consecutive runs: a default run (A) with 5G mid-band and a what-if run (B) with the corresponding mid-band disabled via Network Signal Guru. During each run, we perform bulk file downloads for 3-5 minutes, using tcpdump to capture data traffic and Network Signal Guru to log signaling messages, including serving and candidate cells and their RSRP/RSRQ measurements. We use multiple smartphone models (OnePlus 12R/13R/13 and Samsung Galaxy S23 Ultra) and observe consistent results across devices. We run experiments from September 2025 to June 2026 and collect 114.4 hours of data logs. During experiments, we observe 1,729 unique cells including 771 5G cells, and collect 28.0 M RSRP/RSRQ samples and 2.6 M throughput samples.


2) Structure of files

├── dataset
│   ├── raw
│   │   └── {Date}/cross_layer
│   │       └── {lte,nr}_cross_layer_trace_{tag}.csv
│   └── taskround_list
│       └── taskround_list_{operator}_midband_comparison.csv
│
└── figure
    └── ...

Due to the space limit by Github, we compress and move dataset/raw folder to 
https://mssn3.cs.purdue.edu/owncloud/index.php/s/6XWdgmdJ7V8Urdb


3) Dataset release and its description

-------------------------------------------------------------------------------
dataset/raw/{Date}/cross_layer: 
Contains cross-layer traces collected during each run, including general information (timestamp, GPS coordinates, DL throughput, and serving cell set) and per-serving-cell measurements (RSRP, RSRQ, SNR, CQI, RI, BLER, MAC failure ratio, and per-cell throughput). Information about 5G serving cells is stored in nr_cross_layer_trace_{tag}.csv, while information about 4G serving cells is stored in the corresponding lte_cross_layer_trace_{tag}.csv file with the same tag.
-------------------------------------------------------------------------------
dataset/taskround_list:
Contains a list of taskrounds (runs) and their associated metadata for each operator. The rat_flag field indicates whether a run is conducted under the default setting (5G mid-band enabled) or the what-if setting (5G mid-band disabled).
-------------------------------------------------------------------------------
figure:
Includes plotting scripts (Pgfplots) and used input data of each figure in the paper.
-------------------------------------------------------------------------------
