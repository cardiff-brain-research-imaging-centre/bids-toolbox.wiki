We provide two ways of using the BIDS Toolbox, via RESTful query or using a web user interface.

### REST Endpoint

The following POST methods are provided:

+ createBids(): create a BIDS dataset from a set of DICOM images.
+ updateBids(): appends new image files and metadata to an existing BIDS dataset created by createBids().

These two methods receive arguments in JSON format:

``` js
{
	"scans": {
		"01": {
			"01": "/path to DICOM files for subject 01, scan 01"
		},
		"02": {
			"01": "/path to DICOM files for subject 02, scan 01",
			"02": "/path to DICOM files for subject 02, scan 02"
		}
		}
	},
	"output": "/ path to BIDS dataset in permanent storage",
	"metadata": {
		"modalities": [{
				"tag": "CHARMED",
				"modality": "dwi",
				"type": "dwi"
			},
			{
				"tag": "t1_mprage",
				"modality": "anat",
				"type": "T1w"
			}
		],
		"datasetDescription": {
			"item": "Item to be added to dataset_description.json"
		}
	}
}
```

### Web front-end

The BIDS Toolbox will present a Graphical User Interface in the `localhost:5000` address.

![Screenshot of createBids function in Web GUI](https://raw.githubusercontent.com/ulopeznovoa/bids-toolbox/master/gui/gui_screenshot.png)

### Configuration

File `config.json` contains the configurations parameters for the toolbox. Right now, it allows to enable/disable verbose output console log.
