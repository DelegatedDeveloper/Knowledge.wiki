## Welcome to the Knowledge Delegated Dev wiki! Here are all of the snippets needed to copy and paste.

### Lab 2.1 Step 5:
**Name:** Image Recognition  
**Endpoint:** https://quasiris-image-recognition-automatic-picture-labeling-v1.p.mashape.com/classify_url?imageurl=${imageurl}&plain=1&de=0  

### Lab 2.1 Step 8:  
**Name:** X-Mashape-Key  
**Value:** lCFxRSWnt5mshCiMVkue6TlXKZPpp1qBzgvjsnGzr7tcPipLot  

### Lab 2.1 Step 10:  
**Name:** imageurl  
**Value:** https://images-na.ssl-images-amazon.com/images/I/817LLhPqj7L._SL1500_.jpg  

### Lab 3.1 Step 6:
**Name:** Set image description  
**Form link:** Checked  
**Script:**  
`var restMessage = new sn_ws.RESTMessageV2('Image Recognition', 'Default GET');`  
`restMessage.setStringParameter('imageurl', current.image_url);`  
`var jsonResponse = JSON.parse(restMessage.execute().getBody());`   
`var results = jsonResponse["results"];`  
`var result = results[0];`  
`var description = result["text"];`  
`current.image_description = "Problem with " + description;`  
`current.update();`  
`action.setRedirectURL(current);`  

### Lab 3.1 Step 9:
**Image URL:** https://images-na.ssl-images-amazon.com/images/I/817LLhPqj7L._SL1500_.jpg  

### Lab 4.1 Step 25:
**Title:** Knowledge17 Portal  
**URL:** K17