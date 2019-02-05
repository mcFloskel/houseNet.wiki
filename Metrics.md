### Validation data

|Net|MIoU|AR|AR small|AR medium|AR large|
|---|----|--|--------|---------|--------|
|UNet3|0.8445|0.513|0.229|0.689|0.718|
|UNet3+ASPP|0.8487|0.505|0.229|0.676|0.668|
|DNet|0.8324|0.491|0.222|0.661|0.556|
|RNet|0.8258|0.489|0.212|0.661|0.677|

### Training data

|Net|MIoU|AR|AR small|AR medium|AR large|
|---|----|--|--------|---------|--------|
|UNet3|0.8870|0.537|0.247|0.706|0.746|
|UNet3+ASPP|0.8752|0.528|0.248|0.693|0.691|
|DNet|0.8561|0.511|0.239|0.675|0.572|
|RNet|0.8630|0.509|0.229|0.674|0.678|

### Legend

|Abbreviation|Explanation|
|-|-|
|MIoU|Mean Intersection over Union|
|AR|Average Recall at IoU over 0.5|
|AR small| AR for 0 < segment size < 32^2|
|AR medium| AR for 32^2 < segment size < 96^2|
|AR large| AR for 96^2 < segment size < ...|

### Data distribution

|Segment size|Count (validation)|% (validation)|Count (training)|% (training)|
|-|-|-|-|-|
|Small|6039|38.29|26590|37.00|
|Medium|9374|59.44|43594|60.66|
|Large|357|2.26|1687|2.34|
|All|15770|100|71871|100|