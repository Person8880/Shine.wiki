## Overview
The bans plugin provides an alternative to the default banning system. Bans are stored in the JSON file associated with the plugin. By default, this file is located in config://shine/plugins/Bans.json.

If you have a bans file from the **default NS2** bans system or from **DAK**, **Shine will automatically convert it** on first run, just place it as **Bans.json** in the plugin config directory.

Web bans files can either be the default **NS2 BannedPlayers.json** format or the **Shine bans plugin config** format (note that bans must be in the "Banned" sub-table for the Shine format, so just copy the bans config file to your website if you use the Shine format).

## Config
To add a ban for a player that's not in your server, you can either use the ingame command **sh_banid**, or add it to the file manually. A typical ban config file will look like this:

```json
{
    "DefaultBanTime": 60,
    "GetBansFromWeb": false,
    "BansURL": "",
    "BansSubmitURL": "",
    "BansSubmitArguments": {},
    "GetBansWithPOST": false,
    "MaxSubmitRetries": 3,
    "SubmitTimeout": 5,
    "Banned": {
      "123456": {
        "UnbanTime": 1357055089,
        "Name": "Someone",
        "BannedBy": "Person8880",
        "Duration": 3600,
        "Reason": "Griefing."
      },
      "8765432": {
        "UnbanTime": 0,
        "Name": "Someone else",
        "BannedBy": "Person8880",
        "Duration": 0,
        "Reason": "Trolling."
      },
    }
}
```

If you place bans in the "Banned" table in the same way as "123456" is, you can add bans without touching the game console. Note that the important parts are "UnbanTime" and "Duration". The rest of it is just extra information for you to see what the ban was for and who did it.

If you are loading bans from the web, you can use the default NS2 format to add bans or the format above.

The file should be called "Bans.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins). 

Option | Description
------ | -----------
DefaultBanTime | Time in minutes to ban by default if you do not give a time.
GetBansFromWeb | If set to true, the ban list will be loaded from the URL given in BansURL.
BansURL | URL to get ban data from is GetBansFromWeb is set to true.
BansSubmitURL | URL to submit bans and unbans to.
BansSubmitArguments | Extra arguments to send in the POST request. For example, a private key to authenticate.
GetBansWithPOST | If set to true, then the bans data will be requested using POST and will send the extra keys in "BansSubmitArguments".
MaxSubmitRetries | Sets how many times the plugin should retry sending a ban/unban request if it timed out.
SubmitTimeout | How long, in seconds, with no response before we consider the ban/unban request to be timed out.

## Commands

Command | Chat Command | Arguments | Description
------- | ------------ | --------- | -----------
sh_ban | !ban | \<player\> \<duration\> \<reason\> | Bans the given player for the given duration and reason. Both duration and reason are optional.
sh_unban | !unban | \<steamid\> | Unbans the given Steam ID.
sh_banid | !banid | \<steamid\> \<duration\> \<reason\> | Bans the given Steam ID for the given duration and reason. Player does not have to be in the server (though if they are they will be kicked out).
sh_listbans | N/A | N/A | Lists all stored bans to your console.
sh_forcebansync | N/A | N/A | Forces the plugin to request bans from your website.

## Web API
To submit bans to your website, you need to setup a script that takes the input the bans plugin gives it, and returns a fixed result.

Bans will be made effective immediately upon running the ban command, it won't wait for the web server. However, if the web server returns a JSON response with:
```json
{
    "success": false
}
```
then the ban will be removed. Timeouts to the web server will make it retry. If it reaches the max retries with no response, it assumes the ban should stay and won't try again. You'll need to run the command again to get it to the web server if it didn't.

Ban data is submitted as follows:

`http://www.yoursite.com/submit.php?bandata={JSON data here}&unban=0&yourextrakeys=stuff`

where bandata is the JSON format:
```json
{
    "Name": "Player's name",
    "ID": 654321,
    "Duration": 3600,
    "UnbanTime": 9999999,
    "BannedBy": "Me",
    "BannerID": 123456,
    "Reason": "Witty reason here.",
    "Issued": 900000
}
```
The `UnbanTime` and `Issued` entries are timestamps.

For unbans, data is submitted as follows:

`http://www.yoursite.com/submit.php?unbandata={JSON data here}&unban=1&yourextrakeys=stuff`

where `unbandata` is the JSON format:
```json
{
    "ID": 654321,
    "UnbannerID": 123456
}
```
Note that "UnbannerID" may be 0 for automatic ban removals.

As for bans, return JSON:

```json
{
    "success": true
}
```
to allow the unban to pass, or set `success` to false to get it to reinstate the ban.

## Web API Example
Kindly provided by [Turbine1991](https://github.com/Turbine1991).

```php
<?PHP
  /*
    Name: Simple ban handler by NoM.
    Description: Handles ban and unban queries for writing a shared ban file using Shine.
    Parameters:
      filename - String - Optionally specify the name of the ban file, uses  "BannedPlayers.json" by default. (omit quotes)
      readable - Flag - Format the json output format nicely.
      shine - Flag - Whether to use a Shine ban file, reverts to vanilla when false.
    Requirements:
      Shine
      Have your existing "BannedPlayers.json" (or Shine's) in your web directory.
      Enable write permissions to parent directory & "BannedPlayers.json".
      Configure shine's "Bans.json", providing: "GetBansFromWeb", "BansURL", "BansSubmitURL", "BansSubmitArguments" (optional).

    Test URL:
      http://URL/handle_ban.php?readable&filename=BannedPlayers.json&unban=0&yourextrakeys=stuff&bandata={%22Name%22:%22Player%27s%20name%22,%22ID%22:%20158344410,%22Duration%22:3600,%22UnbanTime%22:%209999999,%22BannedBy%22:%22Me%22,%22BannerID%22:123456,%22Reason%22:%22Witty%20reason%20here.%22,%22Issued%22:%20900000}
  */

  //Sanity check
  if (!isset($_GET['unban']) || !isset($_GET['bandata']))
    die('Missing ban values.');

  //Retrieve data
  $filename = isset($_GET['filename'])? $_GET['filename']: 'BannedPlayers.json';
  $request_unban = intval($_GET['unban']); //Handle unban or ban
  $request_shine = isset($_GET['shine']); //Use either the shine ban data file structure or vanilla

  $ban_action_data = json_decode($_GET['bandata'], true);
  $bans_file_readable = isset($_GET['readable']);

  $bans_file = file_get_contents($filename);
  $bans_config_data = json_decode($bans_file, true); //Store the entire data file in object form; Also maintains table integrity
  ($request_shine)? $bans_data = &$bans_config_data['Banned']: $bans_data = &$bans_config_data; //Retrieve a reference to the actual bans table (shine stores bans in a sub-table)


  //Fix given ban values inconsistencies where applicable
  $key_id = ($request_shine)? 'ID': 'id';

  if (!$request_shine) {
    $ban_action_data['time'] = $ban_action_data['UnbanTime']; //Swap Shine's ban entry key "UnbanTime" to vanilla "time"
    unset($ban_action_data['UnbanTime']);
  }

  //Make lower-case if not already (shine inconsistency)
  if (!isset($ban_action_data[$key_id])) {
    $ban_action_data_temp = Array();

    if (!$request_shine) { //The vanilla bans file contains all lower-case entries
      foreach ($ban_action_data as $key => $value)
        $ban_action_data_temp[strtolower($key)] = $value;
    }

    $ban_action_data = $ban_action_data_temp;
  }

  //Find any existing entries for player
  $ban_index = -1;
  $ban_check_id = $ban_action_data[$key_id];
  for($i = 0; $i < count($bans_data); $i++) {
    if ($bans_data[$i][$key_id] == $ban_check_id) {
      $ban_index = $i;
      break;
    }
  }

  //Remove any existing entry
  if ($ban_index != -1) {
    unset($bans_data[$ban_index]);
    $bans_data = array_values($bans_data);
  }

  //Add ban if required
  if (!$request_unban)
    array_push($bans_data, $ban_action_data);

  //Set json write format (readable or efficient output)
  $json_format = ($bans_file_readable)? JSON_PRETTY_PRINT: 0;

  //Write & backup
  $filename_temp = $filename.'Temp.json';
  $filename_old = '.'.$filename.'Old.json';

  $file_ban = fopen($filename_temp, 'w');
  fwrite($file_ban, json_encode($bans_config_data, $json_format));
  fclose($file_ban);

  rename($filename, $filename_old);
  rename($filename_temp, $filename);

  //Print result as raw json
  echo '{"success":true}';
?>
```
