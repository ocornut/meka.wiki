Don't send the file to an LLM, use a script to extract the missing fields.

This is in powershell:

.\Compare-MekaLangs.ps1 -Path meka.msg
Compare a pair:
.\Compare-MekaLangs.ps1 -Path meka.msg -Base English -Other Deutsch

The script:
[Compare-MekaLangs.ps1.txt](https://github.com/user-attachments/files/27752925/Compare-MekaLangs.ps1.txt)

It gives output like this:

`PS C:\temp> .\Compare-MekaLangs.ps1 -Path meka.msg -Base English -Other Dutch
[English] keys: 364
[Dutch] keys: 354

Missing in [Dutch] (10):
>   Msg_Inputs_GraphicBoardV2
>   Msg_Menu_Debug_LoadStateAndContinue
>   Msg_Menu_Debug_ReloadSymbols
>   Msg_Menu_Debug_StepFrame
>   Msg_Menu_Inputs_GraphicBoardV2
>   Msg_Menu_Machine_PauseEmulation
>   Msg_Menu_Machine_ResetEmulation
>   Msg_Menu_Main_SaveState_NextSlot
>   Msg_Menu_Main_SaveState_PrevSlot
>   Msg_Options_GUI_GameWindowScale

Extra in [Dutch] (0):`