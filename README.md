UNO Q Two-Player Pong
A two-player Pong-style game for the Arduino UNO Q. The built-in 8×13 LED matrix displays the paddles and ball. Four buttons move the paddles, six LEDs show the score, and a piezo buzzer plays game sounds.

Hardware
Arduino UNO Q
4 pushbuttons
6 LEDs
6 current-limiting resistors (220–330 Ω)
Passive piezo buzzer
Breadboard and jumper wires
Wiring
Component	UNO Q pin	Connection
Player 1 up button	D2	Button between D2 and GND
Player 1 down button	D3	Button between D3 and GND
Player 2 up button	D4	Button between D4 and GND
Player 2 down button	D5	Button between D5 and GND
Player 1 score LED 1	D6	D6 → resistor → LED anode; cathode → GND
Player 1 score LED 2	D7	D7 → resistor → LED anode; cathode → GND
Player 1 score LED 3	D8	D8 → resistor → LED anode; cathode → GND
Player 2 score LED 1	D9	D9 → resistor → LED anode; cathode → GND
Player 2 score LED 2	D10	D10 → resistor → LED anode; cathode → GND
Player 2 score LED 3	D11	D11 → resistor → LED anode; cathode → GND
Piezo buzzer positive	D12	Buzzer + to D12
Piezo buzzer negative	GND	Buzzer − to GND
The buttons use INPUT_PULLUP, so no external pull-up resistors are needed. Pressing a button connects its pin to GND. All components must share a GND connection. The LED matrix is built into the UNO Q and requires no external wiring.

Controls and gameplay
Player 1 uses the buttons on D2 and D3.
Player 2 uses the buttons on D4 and D5.
The ball speeds up when a paddle hits it.
The score LEDs light up as points are earned.
The first player to reach 3 points wins.
Press any button after the win animation to restart the match.
Uploading and running
Wire the buttons, LEDs, and buzzer as shown above.
Open the C++ sketch in the Arduino IDE, select the UNO Q, and upload the sketch.
The game uses the Arduino_LED_Matrix library for the built-in display.
The App Lab Python runner is a separate part of the project. App.run(user_loop=loop) only works when loop is a Python function available to that Python app; it cannot directly call the loop() function inside the C++ sketch. The C++ game can run on its own on the UNO Q. To make a Python App Lab app control the game, add a communication bridge between the Python app and the C++ sketch.

Video
https://www.tiktok.com/@francheskitoll/video/7724522484141133074?_r=1&u_code=ei08lj8g2fl1l7&preview_pb=0&sharer_language=en&_d=f2kbj502gbmlbi&share_item_id=7724522484141133074&source=h5_m&timestamp=1798597925&user_id=7451343060715734021&sec_user_id=MS4wLjABAAAAkorQ9yPWLdVNNsJSCti0Exe9r62xFJ9J4R6PLPCbezjpmlobXO5gRr82o0bJsHSQ&social_share_type=0&utm_source=more&utm_campaign=client_share&utm_medium=android&share_iid=7722541136518760210&share_link_id=218a44a3-2fe6-4bdc-b29c-7c2381c468e2&share_app_id=1233&ugbiz_name=MAIN&ug_btm=b8727%2Cb2878&sp_root_share_link_id=218a44a3-2fe6-4bdc-b29c-7c2381c468e2&link_reflow_popup_iteration_sharer=%7B%22click_empty_to_play%22%3A1%2C%22dynamic_cover%22%3A1%2C%22follow_to_play_duration%22%3A-1.0%2C%22profile_clickable%22%3A1%7D&panel_source_v2=share_panel&share_enter_from=personal_homepage&item_author_type=1&enable_checksum=1&sp_level=1&sp_root_u=ei08lj8g2fl1l7&sp_root_d=f2kbj502gbmlbi
