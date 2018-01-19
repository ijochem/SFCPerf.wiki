## Introduction

In this documentation we provide a tutorial of how to use SFCPerf, an automatic performance framework evaluation framework for Service Function Chaining.

SFCPerf describes all experimental configuration as a single workflow and provides automatic environment creation and setup, automatic network configuration, experimental data measurement, experiment execution and control, and data preliminary analysis. It also provides repeatability for experimenting different network functions and virtualization infrastructures. 

The topology of SFCPerf framework is illustrated below.
<img src="https://github.com/ijochem/SFCPerf/raw/master/images/sfcperf-topology.png" width="70%">

More details about SFCPerf framework architecture can be found on SFCPerf [White Paper](https://www.gta.ufrj.br/ftp/gta/TechReports/SMD18.pdf).

## Requirements

**SFC Platform**

OPNFV Danube 3.0 [download](https://www.opnfv.org/software/downloads/release-archives/danube-3-0)

**Visualization Module**

ElasticSearch 6.1.1 [download](https://www.elastic.co/downloads/elasticsearch)

Kibana 6.1.1 [download](https://www.elastic.co/downloads/kibana)

## Usage

Configure the experiment and platform variables in test-file.json.

Run experiment with
  ```
  python JSONReader.py test-file.json
  ```