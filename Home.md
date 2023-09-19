# ⚡⚡⚡ Laravel GoalServe

Simple integration with [GoalServe](https://www.goalserve.com/) API for Laravel.

![Laravel media removable](https://github.com/codebuglab/laravel-goalserve/raw/main/logo.png)

# Setup
## Installation

To install this package through composer run the following command in the terminal

```bash
composer require codebuglab/laravel-goalserve
```
## Publish
You have to publish config file with this artisan command:
```bash
php artisan vendor:publish --provider="CodeBugLab\GoalServe\GoalServeServiceProvider"
```
- File `goalserve.php` will be publish in `config` folder after that.
- Then you have to put your goalserve api key in your `env` file like this `GOALSERVE_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`.
- The default language of api response is `en`,If the returned data from the API should be in another language, set the GOALSERVE_API_LANGUAGE key in your `env`, eg. like this: `GOALSERVE_API_LANGUAGE=ar`.

# Instructions
- You can use goalserve api and get information your want, first take a quick look at [official api description page](https://www.goalserve.com/en/sport-data-feeds/soccer-api/description).
- You should contact them to get api documentation or a free trial, [Click Here](https://www.goalserve.com/en/contact-us).
- For all next API requests you have to use GoalServe facade 
```php
use CodeBugLab\GoalServe\Facades\GoalServe;
```