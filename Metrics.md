### Validation data

|Net|MIoU|Acc|AR|AR small|AR medium|AR large|
|---|----|---|--|--------|---------|--------|
|UNet3|0.8741|0.9526|0.513|0.229|0.689|0.718|
|UNet3+ASPP|0.8631|0.9507|0.505|0.229|0.676|0.668|
|DNet|0.8455|0.9430|0.491|0.222|0.661|0.556|
|RNet|0.8532|0.9463|0.489|0.212|0.661|0.677|

### Training data

|Net|MIoU|Acc|AR|AR small|AR medium|AR large|
|---|----|---|--|--------|---------|--------|
|UNet3|0.8870|0.9574|0.537|0.247|0.706|0.746|
|UNet3+ASPP|0.8752|0.9535|0.528|0.248|0.693|0.691|
|DNet|0.8561|0.9452|0.511|0.239|0.675|0.572|
|RNet|0.8630|0.9486|0.509|0.229|0.674|0.678|

### Legend

|Abbreviation|Explanation|
|-|-|
|MIoU|Mean Intersection over Union|
|Acc|Binary Accuracy|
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