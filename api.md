wikispeech

Use "curl -X OPTIONS https://morf.se/wikispeech/" to get up-to-date information on the api.

	OPTIONS
	GET
	POST

	Arguments:
		input (required)
		lang  (required)
		textprocessor  (default: default textprocessor for language)
		voice  (default: default voice for language)
		input_type  (text|ssml (not yet implemented). Default: text)
		output_type (json|wav (not yet implemented). Default: json)




wikispeech/textprocessing

Use "curl -X OPTIONS https://morf.se/wikispeech/textprocessing/" to get up-to-date information on the api.


	OPTIONS ?
	GET
	POST

	Arguments:
		input (required)
		lang  (required)
		textprocessor  (default: default textprocessor for language)
		input_type  (text|ssml (not yet implemented). Default: text)
		output_type (json. Default: json)

wikispeech/synthesis

Use "curl -X OPTIONS https://morf.se/wikispeech/synthesis/" to get up-to-date information on the api.


	OPTIONS ?
	GET
	POST

	Arguments:
		input  (required)
		lang   (required)
		voice  (default: default voice for language)
		output_type (json|wav? (not yet implemented). Default: json)
