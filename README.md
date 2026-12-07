# Wheel–ground contact evidence for mobile robots

The two packages below document different engineering tasks. Use the wheel test to inspect low-speed rolling resistance and the robot logs to inspect real multichannel motion. A model or operating condition can be requested through the corresponding links.

## Rotacaster R2-1258-95/S10 rolling-resistance summaries

Twenty published single-wheel conditions from Sławomir Duda, Grzegorz Gembalczyk, Tomasz Machoczek and Zygmunt Kowalik (2025). The authors tested a 125 mm polyurethane omni wheel on concrete and anodized aluminum at 22 °C and 1.67 mm/s, with five wheel orientations and two normal loads. The lower load is 117.7 N in the method and 117.8 N in the tables. The upper load is 215.8 N. The extracted values retain the published table labels and signs. These are quasi-static rolling-resistance summaries. The authors' per-sample forces, powered traction, and slip under operating speeds are outside this package.

[Download Rotacaster ZIP](./rotacaster-r2-1258-95-rolling-summary-p07.zip) · [Original paper, tables 2 and 3](https://doi.org/10.3390/s25165026) · [Manufacturer's wheel catalog](https://assets.cdn.thewebconsole.com/S3WEB707/images/125mm-Rotacaster-Wheel-Catalog-Nov-2017.pdf) · [Exact SKU retailer](https://catalog.monroeengineering.com/item/rotacasters/rotacasters-125mm/r2-1258-95-s10-1).

[Request rolling-resistance, traction or slip data for a different wheel, floor and load](https://robotasset.qinhuanfireflyhk.chatgpt.site/en/request?intent=buy-data&entry=data&lp=research&v=outcome&category=mobility&utm_source=github&utm_campaign=round1_us_sg&utm_content=p07_rotacaster_github).

## WMID omni-robot drive telemetry

Nemec, Versano, Simak, Gregor, Savin, Kekelak and Klein (2025), Wheel-Mounted Inertial Datasets, Figshare v7. Published by the WMID authors, with robot experiments at the University of Žilina. The package selects `trial08` and `trial16` from a four-wheel omnidirectional platform. It includes 12 native device files with 48,509 rows and two author-synchronized tables with 9,050 rows. The asynchronous streams and aligned tables have different time bases. Wheel motor speed and torque are drive feedback. Independent shaft calibration, per-wheel normal force, floor material and ground-truth slip remain unverified. The log is useful for telemetry alignment and platform-motion analysis.

[Download WMID ZIP](./wmid-omni-robot-wheel-drive-telemetry-p07.zip) · [Original Figshare v7 dataset](https://doi.org/10.6084/m9.figshare.27129999.v7) · [Dataset paper](https://doi.org/10.1038/s41597-025-06224-w) · [Author repository](https://github.com/ansfl/WID/tree/d0c5a053c44c7e0f92af069f9e0d79c96c5bdb72).

[Request drive telemetry or wheel-contact measurements for a specific setup](https://robotasset.qinhuanfireflyhk.chatgpt.site/en/request?intent=buy-data&entry=data&lp=research&v=outcome&category=mobility&utm_source=github&utm_campaign=round1_us_sg&utm_content=p07_wmid_github).

## Licenses and contact

Original Rotacaster article table data and WMID v7 data are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The two ZIPs retain the original publications, author credit and file-by-file licensing. Phynectra's named documentation and reader scripts use [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) as indicated inside each ZIP. See the [license index](LICENSES.md).

[Phynectra Robotics website](https://robotasset.qinhuanfireflyhk.chatgpt.site/en) · [contact@phynectra.com](mailto:contact@phynectra.com)

## Entity knowledge

[Rotacaster R2-1258-95/S10 entity record](entities/mechanical/rotacaster-r2-1258-95-s10/README.md). Open the exact wheel's 20-row rolling-resistance CSV and documented test conditions.
