# Step 3: Build and Run the Tutorial App

**NOTE:** You must complete the previous steps of this tutorial before proceeding.

This tutorial app will get you started with the FamilySearch JavaScript SDK.

To complete the tutorial you will alternate between running and editing the tutorial.html file.

## Create and run tutorial.html
1. Copy the following code into a text file using your editor.
  ```  
  <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="utf-8">
      <meta http-equiv="X-UA-Compatible" content="IE=edge">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>Tutorial App - FamilySearch JavaScript SDK</title>
      <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
      <script src="//cdn.jsdelivr.net/familysearch-javascript-sdk/2.0.4/familysearch-javascript-sdk.min.js"></script> 
    </head>
    <body>
    <h2>Welcome to the FamilySearch JavaScript SDK Tutorial!!!</h2>  
  
    <!-- AUTHENTICATE -->
  
    <!-- READ CURRENT TREE PERSON  -->
  
    <!-- SEARCH -->

    <!-- READ PID -->
  
    </body>
  </html>

  ```
2. Name the file tutorial.html and save it in your project folder.
3. In a browser, load `http://127.0.0.1:8080/tutorial.html`, then return to these instructions

## Authenticate with FamilySearch
Your app must first authenticate a user with FamilySearch. 
To authenticate you must use an app key that is assigned to your app by FamilySearch.
This app key is used to obtain an access token which is required by each FamilySearch API endpoint.

1. Insert the following AUTHENTICATE code into the tutorial.html file.
  The `require` command and `use` command enable the PHP SDK library. 

  ```
  <script>  // Instantiate the SDK client
    var client = new FamilySearch({  
      // Copy your app key into the client_id parameter
      client_id: 'YOURAPPKEYGOESHERE',
      redirect_uri: 'http://127.0.0.1:8080',
        // Store the access token in a cookie so that the user doesn't have to
      // login every time the page loads
      save_access_token: true,
  
      // Set the sandbox as the testing environment
      environment: 'sandbox'
    });

    var login = function() {
      client.getAccessToken().then(function(){
        return client.getCurrentUser();
      }).then(function(response) {
        $('#user-info').append('CONGRATULATIONS!!! User '+response.getUser().getContactName()+' is signed in.<br><br>Now continue with the next step specified in tutorial.html.');
      });
    };
  </script>
  <a href="#" onclick="login()"><h2>Step 1. Click to SIGN IN</h2></a><br><br>
  <div id="user-info"></div>


  ```

2. Find your app key in the FamilySearch Developer website on the [My Apps](https://grms.force.com/Developer/FSDev_MyAppsListPage) page.
3. Copy your app key into the designated line of the SETUP code.
4. Insert the following AUTHENTICATE code into the tutorial.php file.

  ```
  if(!isset($_SESSION['fs_access_token'])){ // AUTHENTICATE
    if(!isset($_GET['code'])) { // GET AN AUTHORIZATION CODE     
    header('Location: ' . $client->getOAuth2AuthorizationURI());
    }
    // LOAD $code FROM THE URI PARAMS
    $code = $_GET['code'];
    // EXCHANGE THE AUTHORIZATION CODE FOR AN ACCESS TOKEN, AND STORE IT IN A SESSION VARIABLE
    $_SESSION['fs_access_token'] = $client->authenticateViaOAuth2AuthCode($code)->getAccessToken();
  }
  ?>
  <h3>CONGRATULATIONS! Your user is authenticated.</h3>
    <p>The access token (Client ID) is:<br> 
    <?=$_SESSION['fs_access_token']?> <br>
    It has been stored in a session so that future interactions in this tutorial are authenticated.</p>
  <h3>(Now, update the tutorial app to READ CURRENT USER.)</h3>
  <?php

  ```
5. Save tutorial.php and refresh the page that is running it in your browser.

## Read the Current User
With your access token you can now use any of the methods in the PHP SDK.
Start by reading the current user in the FamilySearch Tree.

1. Insert the following READ CURRENT USER code into the tutorial.php file.

  ```
    echo "<h1>Read Current User</h1>";       
    // READ THE CURRENT USER PERSON AND SAVE THE RESPONSE
    $response = $client->familytree()->readPersonForCurrentUser();
    // GET THE PERSON FROM THE RESPONSE
    $person = $response->getPerson();
    // DISPLAY THE CURRENT USER INFO
    printPerson($person);
    echo "<h3>(Now update the tutorial app to SEARCH for users.)</h3>";
  ```

2. Save tutorial.php and refresh the page that is running it in your browser.

## Search for People in the Tree
You can specify search criteria to perform a search for people in the tree.
 
1. Insert the following SEARCH code into the tutorial.php file.
  There are many search and display options you can program.
  This tutorial shows only a few.

  ```
  ?>		
  <h1>Search for a Person by Name</h1>
    <form action="" method="post">
      <p>Enter Last Name (surname): <input type="text" name="lastname" /></p>
    </form>
  
  <?php
  if (isset($_POST['lastname'])) {
    // CONSTRUCT THE SEARCH QUERY
    $query = new Gedcomx\Rs\Client\Util\GedcomxPersonSearchQueryBuilder();
    // LOAD THE SEARCH PARAMETER(S)INTO THE QUERY STRUCTURE 
    $query->surname($_POST['lastname']);
    // PERFORM THE SEARCH
    $searchResponse = $client->familytree()->searchForPersons($query);
    if ($searchResponse->getResults()) { // MATCHES FOUND
      // Get the matching results
      $entries = $searchResponse->getResults()->getEntries();
  
      {   // DISPLAY THE RESULTS
  ?>
      <h3>Search Results</h3>
      <table class="table">
        <tr>
        <th>Id</th>
        <th>Name</th>
        <th>Birth</th>
        </tr>
  <?php				
      foreach($entries as $entry){
        // Each $entry can contain spouses and parents as well as the
        // matched person. The $entry ID is the ID of the matched person.
        $personId = $entry->getId();
        $gedcomx = $entry->getContent()->getGedcomx();
        foreach($gedcomx->getPersons() as $person){
          // When examining the gedcomx content, we only display the matched person.
          if($person->getId() === $personId){
            $display = $person->getDisplayExtension();
  ?>
        <tr>
        <td><?= $person->getId(); ?></td>
        <td><?= $display->getName(); ?></td>
        <td><?= $display->getBirthDate(); ?></td>
        </tr>
  <?php			  
            }
          }
        }
        echo '</table>';
      } // END DISPLAY THE RESULTS
      echo "<h3>(Now update the tutorial app to READ PID.)</h3>";
    } // END MATCHES FOUND
  } 

  ```
2. Save tutorial.php and refresh the page that is running it in your browser.
3. Perform a few searches to demonstrate the search capability.

## Read a Tree Person by Person ID
If you know a person ID (PID) of someone in the Tree you can read the details of that person.
 
1. Insert the following READ PID code into the tutorial.php file.

  ```
  ?>
  <h1>Read a Person by Person ID</h1>
  <form action="" method="post">
    <p>Enter a Person ID: <input type="text" name="pid" /></p>
  </form>
  
  <?php
    if (isset($_POST['pid'])) {	
      // READ THE PERSON AND SAVE THE RESPONSE
      $response = $client->familytree()->readPersonById($_POST['pid']);
      // GET THE PERSON FROM THE RESPONSE
      $person = $response->getPerson(); if (!$person) exit;
      // DISPLAY THE PERSON INFO
      echo "<h3>The person is:</h3>";
      printPerson($person);
      echo "<h1>CONGRATULATIONS!!! You finished the coding part of the tutorial.</h1><h3>(Now use the PHP SDK documentation as explained in the tutorial.)</h3>";
    } 
  ```
2. Save tutorial.php and refresh the page that is running it in your browser.
3. Use a person ID from your search to read that person by PID.

## (Proceed to [Step 4](https://github.com/FamilySearch/gedcomx-php/wiki/Using-the-SDK-Documentation) of the tutorial if Desired.)


## (Proceed to [Step 4](https://github.com/FamilySearch/familysearch-javascript-sdk/wiki/Using-the-SDK-Documentation) if Desired.)