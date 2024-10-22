Welcome to the Simple Localization with CSV wiki!
Simple Localization with CSV - Readme - 2024

Test Example Map
Open Unreal [Edit](https://github.com/vimhe/Simple-Localization/wiki/Home/_edit)or. image

Modify localization data
Add other data tables and put them in this folder image

Change Language
Blueprint method: image

C++ method: UGameInstance* GameInstance = UGameplayStatics::GetGameInstance(this); ULocalizationSubsystem* LocalizationSubsystem = GameInstance->GetSubsystem(); LocalizationSubsystem->SetLanguage("English");

Get Localization Data
Blueprint method: image

C++ method: UGameInstance* GameInstance = UGameplayStatics::GetGameInstance(this); ULocalizationSubsystem* LocalizationSubsystem = GameInstance->GetSubsystem(); FString text = LocalizationSubsystem->Localize("Menu.Title");

How to Add Another Language
Add a column language on CSV image

example: Japanese
Add Japanese text on csv

image image

close csv.

open unreal,open blueprint MenuWidget
image

find LanCombo, find default options and add 日本語 image

modify function LanguageChanged: image

modify function GetNativeLanguage: image

find c++ file: ULocalizationSubsystem.cpp,find SetLanguage function

void ULocalizationSubsystem::SetLanguage(FString language)

add Japanese

image

This is the end. Let's see the running effect.Please close the csv file before running！

image

Call Change Language methods can directly use

Example of can be found @ Youtube: https://youtu.be/3rAR3AMReqE
