# Avance de las funciones

Generado con `python tools/re/progress.py --write`; no editar a mano.
Descubierta = con nombre en `config/symbols/`. Escrita = reescrita a mano en `src/overrides/` (no implica verificada).
El total es aproximado (mapa de Ghidra).
Enganchadas (config/overrides.txt): 1476. Probadas en el juego (config/overrides_tested.txt): 22 de 1076 escritas.

| Zona | Total | Descubiertas | Escritas a mano |
|---|---|---|---|
| Juego | 10786 | 780 (7.23 %) | 1076 (9.98 %) |
| Pantalla de idiomas | 41 | 41 (100.00 %) | 41 (100.00 %) |

Reemplazos automaticos (`overrides_auto.inc`; pasaje mecanico, no es codigo entendido, no cuenta como escrita): 6255.

Recompiladas en total (a mano + automaticas): 7331 de 10786 funciones (67.97 %).

Reparto de `tools/re/triage.py` (por instrucciones; detalle en `TRIAGE.csv`):

| Clase | Funciones |
|---|---|
| estandar | 4922 |
| biblioteca | 3455 |
| trivial | 1408 |
| vectorial | 1001 |
| total | 10786 |

| Direccion | Nombre | Confianza | Escrita | Probada en el juego |
|---|---|---|---|---|
| 0x00100380 | operator_delete_array_00100380 | alta | no | no |
| 0x00100400 | operator_delete_00100400 | alta | no | no |
| 0x00100480 | operator_new_array_00100480 | alta | no | no |
| 0x00100590 | operator_new_00100590 | alta | no | no |
| 0x00101460 | memory_allocator_init_00101460 | media | no | no |
| 0x00101F50 | CallFnPtrTable | alta | no | no |
| 0x00101F90 | destroy_new_array_00101F90 | alta | no | no |
| 0x00102030 | destroy_array_00102030 | alta | no | no |
| 0x001020B0 | construct_array_001020B0 | alta | no | no |
| 0x001022A0 | construct_new_array_001022A0 | alta | no | no |
| 0x00102800 | RunFnPtrTable | alta | no | no |
| 0x00102B80 | (sin nombre) | - | si | no |
| 0x001030F0 | (sin nombre) | - | si | no |
| 0x00103260 | (sin nombre) | - | si | no |
| 0x00103F90 | (sin nombre) | - | si | no |
| 0x001184A0 | ee_disable_interrupts_001184A0 | alta | no | no |
| 0x001184F8 | ee_enable_interrupts_001184F8 | alta | no | no |
| 0x0011CE70 | libm_cosf_0011CE70 | alta | no | no |
| 0x0011CF48 | libm_fabsf_0011CF48 | alta | no | no |
| 0x0011CF70 | libm_floorf_0011CF70 | alta | no | no |
| 0x0011D110 | libm_sinf_0011D110 | alta | no | no |
| 0x00124C08 | libc_memcpy_00124C08 | alta | no | no |
| 0x00124DC0 | libc_memset_00124DC0 | alta | no | no |
| 0x00127440 | libc_strcpy_00127440 | alta | no | no |
| 0x00127558 | libc_strlen_00127558 | alta | no | no |
| 0x00135B00 | maybe_FrameEndWait | baja | no | no |
| 0x00135C90 | get_pads_00135C90 | alta | no | no |
| 0x00136040 | game_construct_00136040 | alta | no | no |
| 0x001363C0 | get_game_001363C0 | alta | no | no |
| 0x00136DC0 | task_destruct_00136DC0 | alta | no | no |
| 0x00136ED0 | task_construct_00136ED0 | media | no | no |
| 0x00137320 | task_add_child_00137320 | media | no | no |
| 0x00137A80 | (sin nombre) | - | si | no |
| 0x00137BF0 | (sin nombre) | - | si | no |
| 0x00137CA0 | mat4_copy_00137CA0 | alta | si | no |
| 0x00137D00 | (sin nombre) | - | si | no |
| 0x00137DB0 | (sin nombre) | - | si | no |
| 0x00139700 | game_mode_thousand_day_war_00139700 | alta | no | no |
| 0x001397D0 | game_mode_demo_fight_001397D0 | alta | no | no |
| 0x001398A0 | game_mode_demo_story_001398A0 | alta | no | no |
| 0x00139970 | game_mode_title_00139970 | alta | no | no |
| 0x00139B90 | game_mode_opening_movie_00139B90 | alta | no | no |
| 0x00139C60 | game_mode_logos_00139C60 | alta | no | no |
| 0x00139D60 | game_mode_memory_card_00139D60 | alta | no | no |
| 0x0013A160 | game_mode_language_select_0013A160 | alta | no | no |
| 0x0013A250 | game_mode_debug_blank_0013A250 | alta | no | no |
| 0x0013A400 | game_mode_boot_0013A400 | alta | no | no |
| 0x0013A520 | game_sequence_update_0013A520 | media | no | no |
| 0x0013A8C0 | game_sequence_construct_0013A8C0 | alta | no | no |
| 0x0013B120 | pad_get_repeated_0013B120 | alta | no | no |
| 0x0013B180 | pad_get_pressed_0013B180 | alta | no | no |
| 0x0013B1E0 | pad_get_held_0013B1E0 | alta | no | no |
| 0x0013B240 | pad_get_port_state_0013B240 | alta | no | no |
| 0x0013B7A0 | (sin nombre) | - | si | no |
| 0x0013BA40 | pad_read_ports_0013BA40 | alta | no | no |
| 0x0013D810 | (sin nombre) | - | si | no |
| 0x0013DBC0 | (sin nombre) | - | si | no |
| 0x0013DD30 | (sin nombre) | - | si | no |
| 0x0013E100 | (sin nombre) | - | si | no |
| 0x0013E860 | (sin nombre) | - | si | no |
| 0x0013EAD0 | (sin nombre) | - | si | no |
| 0x0013EF70 | time_scale_start_0013EF70 | media | no | no |
| 0x0013F7F0 | (sin nombre) | - | si | no |
| 0x0013F910 | (sin nombre) | - | si | no |
| 0x0013F9F0 | (sin nombre) | - | si | no |
| 0x0013FB20 | (sin nombre) | - | si | no |
| 0x0013FC00 | (sin nombre) | - | si | no |
| 0x0013FD30 | (sin nombre) | - | si | no |
| 0x0013FE50 | (sin nombre) | - | si | no |
| 0x0013FF00 | (sin nombre) | - | si | no |
| 0x00140930 | text_window_destruct_00140930 | alta | no | no |
| 0x00140A90 | text_window_construct_00140A90 | alta | no | no |
| 0x00140D50 | text_window_update_00140D50 | media | no | no |
| 0x00142380 | text_window_show_line_00142380 | alta | no | no |
| 0x00142400 | text_window_set_line_00142400 | alta | no | no |
| 0x00142660 | (sin nombre) | - | si | no |
| 0x00142E40 | (sin nombre) | - | si | no |
| 0x001433B0 | (sin nombre) | - | si | no |
| 0x00143960 | (sin nombre) | - | si | no |
| 0x001448D0 | (sin nombre) | - | si | no |
| 0x00144E40 | (sin nombre) | - | si | no |
| 0x001450F0 | (sin nombre) | - | si | no |
| 0x001453D0 | (sin nombre) | - | si | no |
| 0x00145430 | (sin nombre) | - | si | no |
| 0x00145470 | (sin nombre) | - | si | no |
| 0x00145500 | (sin nombre) | - | si | no |
| 0x00145540 | (sin nombre) | - | si | no |
| 0x00145610 | (sin nombre) | - | si | no |
| 0x00145890 | (sin nombre) | - | si | no |
| 0x00145C40 | (sin nombre) | - | si | no |
| 0x001460A0 | (sin nombre) | - | si | no |
| 0x00146840 | (sin nombre) | - | si | no |
| 0x00146EA0 | (sin nombre) | - | si | no |
| 0x001474E0 | vec4_assign_001474E0 | alta | si | no |
| 0x00147510 | (sin nombre) | - | si | no |
| 0x00147610 | (sin nombre) | - | si | no |
| 0x00147860 | (sin nombre) | - | si | no |
| 0x00147890 | (sin nombre) | - | si | no |
| 0x001479B0 | (sin nombre) | - | si | no |
| 0x00147BF0 | (sin nombre) | - | si | no |
| 0x00147DB0 | (sin nombre) | - | si | no |
| 0x00147E60 | (sin nombre) | - | si | no |
| 0x00148FD0 | (sin nombre) | - | si | no |
| 0x00149420 | (sin nombre) | - | si | no |
| 0x00149B10 | (sin nombre) | - | si | no |
| 0x0014A0B0 | (sin nombre) | - | si | no |
| 0x0014C0B0 | sprite_destruct_0014C0B0 | media | no | no |
| 0x0014C240 | sprite_construct_0014C240 | media | no | no |
| 0x0014C5C0 | sprite_set_position_0014C5C0 | media | si | no |
| 0x0014C5F0 | sprite_set_depth_0014C5F0 | media | no | no |
| 0x0014D560 | texture_destruct_0014D560 | media | no | no |
| 0x0014D5C0 | texture_construct_0014D5C0 | media | no | no |
| 0x0014DA00 | (sin nombre) | - | si | no |
| 0x0014DA30 | (sin nombre) | - | si | no |
| 0x0014DD60 | (sin nombre) | - | si | no |
| 0x0014E220 | (sin nombre) | - | si | no |
| 0x0014E4A0 | (sin nombre) | - | si | no |
| 0x0014EC90 | (sin nombre) | - | si | no |
| 0x0014ECA0 | (sin nombre) | - | si | no |
| 0x0014EEA0 | (sin nombre) | - | si | no |
| 0x0014F130 | (sin nombre) | - | si | no |
| 0x0014F930 | (sin nombre) | - | si | no |
| 0x0014FAC0 | (sin nombre) | - | si | no |
| 0x0014FE00 | (sin nombre) | - | si | no |
| 0x00150870 | (sin nombre) | - | si | no |
| 0x00151DC0 | (sin nombre) | - | si | no |
| 0x00151F80 | (sin nombre) | - | si | no |
| 0x00152E40 | (sin nombre) | - | si | no |
| 0x00153C50 | (sin nombre) | - | si | no |
| 0x00154140 | file_request_is_busy_00154140 | alta | no | no |
| 0x00154200 | file_id_variant_00154200 | media | no | no |
| 0x001546C0 | afs_close_001546C0 | media | no | no |
| 0x001546F0 | afs_open_001546F0 | alta | no | no |
| 0x00154760 | file_name_by_id_00154760 | alta | no | no |
| 0x00154790 | file_request_size_00154790 | alta | no | no |
| 0x001547D0 | file_request_release_001547D0 | alta | no | no |
| 0x001549B0 | file_request_read_001549B0 | alta | no | no |
| 0x00154A70 | file_id_by_name_00154A70 | alta | no | no |
| 0x00154B70 | file_request_by_name_00154B70 | alta | no | no |
| 0x00154C20 | file_request_by_id_00154C20 | alta | no | no |
| 0x00154CD0 | file_request_destruct_00154CD0 | media | no | no |
| 0x00154D40 | file_request_construct_00154D40 | media | no | no |
| 0x00155110 | (sin nombre) | - | si | no |
| 0x00155250 | (sin nombre) | - | si | no |
| 0x00155710 | (sin nombre) | - | si | no |
| 0x00155810 | (sin nombre) | - | si | no |
| 0x00155CF0 | (sin nombre) | - | si | no |
| 0x00155F30 | (sin nombre) | - | si | no |
| 0x001561C0 | (sin nombre) | - | si | no |
| 0x001564D0 | (sin nombre) | - | si | no |
| 0x00156540 | (sin nombre) | - | si | no |
| 0x00157730 | (sin nombre) | - | si | no |
| 0x00157FB0 | (sin nombre) | - | si | no |
| 0x00158230 | (sin nombre) | - | si | no |
| 0x001588C0 | camera_rig_advance_animation_001588C0 | alta | no | no |
| 0x00158BA0 | camera_rig_set_animation_00158BA0 | alta | no | no |
| 0x00158CA0 | camera_rig_sample_animation_00158CA0 | alta | si | no |
| 0x00159460 | (sin nombre) | - | si | no |
| 0x00159760 | camera_rig_construct_00159760 | media | no | no |
| 0x001597F0 | camera_rig_look_at_001597F0 | alta | si | no |
| 0x00159920 | mat4_copy_plain_00159920 | alta | si | no |
| 0x00159950 | mat4_copy_b_00159950 | alta | si | no |
| 0x00159EF0 | (sin nombre) | - | si | no |
| 0x00159F20 | (sin nombre) | - | si | no |
| 0x0015A3D0 | (sin nombre) | - | si | no |
| 0x0015B7D0 | (sin nombre) | - | si | no |
| 0x0015C250 | (sin nombre) | - | si | no |
| 0x0015C3C0 | (sin nombre) | - | si | no |
| 0x0015CB20 | (sin nombre) | - | si | no |
| 0x0015CBA0 | (sin nombre) | - | si | no |
| 0x0015CF20 | (sin nombre) | - | si | no |
| 0x0015D340 | (sin nombre) | - | si | no |
| 0x0015DE70 | camera_destroy_0015DE70 | media | no | no |
| 0x0015E260 | (sin nombre) | - | si | no |
| 0x0015E490 | camera_set_half_fov_0015E490 | alta | no | no |
| 0x0015E4C0 | (sin nombre) | - | si | no |
| 0x0015E9E0 | camera_construct_0015E9E0 | media | no | no |
| 0x0015F150 | (sin nombre) | - | si | no |
| 0x0015FC40 | (sin nombre) | - | si | no |
| 0x0015FF50 | (sin nombre) | - | si | no |
| 0x001607D0 | (sin nombre) | - | si | no |
| 0x00160DC0 | object_set_mat4_then_call_00160DC0 | alta | si | no |
| 0x00160E00 | (sin nombre) | - | si | no |
| 0x00162F20 | (sin nombre) | - | si | no |
| 0x00163CA0 | (sin nombre) | - | si | no |
| 0x00166320 | stage_create_scenery_00166320 | alta | no | no |
| 0x00167130 | (sin nombre) | - | si | no |
| 0x00168A60 | (sin nombre) | - | si | no |
| 0x00168B10 | (sin nombre) | - | si | no |
| 0x00169300 | (sin nombre) | - | si | no |
| 0x00169670 | (sin nombre) | - | si | no |
| 0x0016A2E0 | (sin nombre) | - | si | no |
| 0x0016A630 | (sin nombre) | - | si | no |
| 0x0016AA80 | vec4_assign_with_origin_first_0016AA80 | alta | si | no |
| 0x0016AAB0 | (sin nombre) | - | si | no |
| 0x0016AE70 | (sin nombre) | - | si | no |
| 0x0016AF20 | object_store_middle_float_and_call_0016AF20 | alta | si | no |
| 0x0016B410 | (sin nombre) | - | si | no |
| 0x0016C000 | object_factory_by_type_0016C000 | alta | no | no |
| 0x001838D0 | object_pool_reserve_001838D0 | alta | no | no |
| 0x00188330 | (sin nombre) | - | si | no |
| 0x00188430 | (sin nombre) | - | si | no |
| 0x00188460 | (sin nombre) | - | si | no |
| 0x00188A10 | screen_fade_is_done_00188A10 | alta | no | no |
| 0x00188AC0 | screen_fade_update_00188AC0 | alta | si | no |
| 0x00188CB0 | (sin nombre) | - | si | no |
| 0x00188D90 | (sin nombre) | - | si | no |
| 0x00188E40 | (sin nombre) | - | si | no |
| 0x00188F20 | screen_fade_start_00188F20 | alta | si | no |
| 0x00189000 | (sin nombre) | - | si | no |
| 0x00189070 | (sin nombre) | - | si | no |
| 0x00189300 | lzss_decompress_00189300 | alta | si | no |
| 0x0018AA50 | (sin nombre) | - | si | no |
| 0x0018BEE0 | (sin nombre) | - | si | no |
| 0x0018C2E0 | (sin nombre) | - | si | no |
| 0x0018C680 | (sin nombre) | - | si | no |
| 0x0018CA30 | (sin nombre) | - | si | no |
| 0x0018E790 | (sin nombre) | - | si | no |
| 0x0018F490 | (sin nombre) | - | si | no |
| 0x00191B50 | (sin nombre) | - | si | no |
| 0x001948A0 | (sin nombre) | - | si | no |
| 0x00196930 | (sin nombre) | - | si | no |
| 0x00196F90 | (sin nombre) | - | si | no |
| 0x00197080 | (sin nombre) | - | si | no |
| 0x001975C0 | (sin nombre) | - | si | no |
| 0x00198780 | (sin nombre) | - | si | no |
| 0x00198B20 | (sin nombre) | - | si | no |
| 0x00198BD0 | (sin nombre) | - | si | no |
| 0x00198E10 | (sin nombre) | - | si | no |
| 0x00198EA0 | (sin nombre) | - | si | no |
| 0x0019AB10 | character_select_update_0019AB10 | alta | si | no |
| 0x0019D000 | (sin nombre) | - | si | no |
| 0x0019D5E0 | vec4_from_vec3_w0_0019D5E0 | alta | si | no |
| 0x0019D610 | vec4_from_vec3_w1_0019D610 | alta | si | no |
| 0x0019D9D0 | (sin nombre) | - | si | no |
| 0x0019DBB0 | (sin nombre) | - | si | no |
| 0x0019DC10 | (sin nombre) | - | si | no |
| 0x0019DD30 | (sin nombre) | - | si | no |
| 0x0019E820 | (sin nombre) | - | si | no |
| 0x0019EB60 | (sin nombre) | - | si | no |
| 0x0019EE20 | (sin nombre) | - | si | no |
| 0x0019EE40 | (sin nombre) | - | si | no |
| 0x0019EF60 | (sin nombre) | - | si | no |
| 0x0019F320 | (sin nombre) | - | si | no |
| 0x0019F520 | (sin nombre) | - | si | no |
| 0x0019FB40 | (sin nombre) | - | si | no |
| 0x001A00D0 | (sin nombre) | - | si | no |
| 0x001A0110 | (sin nombre) | - | si | no |
| 0x001A0120 | (sin nombre) | - | si | no |
| 0x001A0250 | (sin nombre) | - | si | no |
| 0x001A06D0 | (sin nombre) | - | si | no |
| 0x001A09B0 | (sin nombre) | - | si | no |
| 0x001A1650 | (sin nombre) | - | si | no |
| 0x001A1730 | (sin nombre) | - | si | no |
| 0x001A18B0 | (sin nombre) | - | si | no |
| 0x001A1990 | (sin nombre) | - | si | no |
| 0x001A7350 | (sin nombre) | - | si | no |
| 0x001A7740 | (sin nombre) | - | si | no |
| 0x001A7B60 | (sin nombre) | - | si | no |
| 0x001A8700 | (sin nombre) | - | si | no |
| 0x001A8810 | (sin nombre) | - | si | no |
| 0x001A89C0 | (sin nombre) | - | si | no |
| 0x001AA0C0 | (sin nombre) | - | si | no |
| 0x001AA680 | (sin nombre) | - | si | no |
| 0x001AA6A0 | (sin nombre) | - | si | no |
| 0x001AA6E0 | (sin nombre) | - | si | no |
| 0x001AA930 | (sin nombre) | - | si | no |
| 0x001AAAC0 | (sin nombre) | - | si | no |
| 0x001AB230 | (sin nombre) | - | si | no |
| 0x001AB3A0 | (sin nombre) | - | si | no |
| 0x001AB3B0 | (sin nombre) | - | si | no |
| 0x001AB3F0 | (sin nombre) | - | si | no |
| 0x001AB4D0 | (sin nombre) | - | si | no |
| 0x001ABDA0 | (sin nombre) | - | si | no |
| 0x001ABF70 | (sin nombre) | - | si | no |
| 0x001AC200 | (sin nombre) | - | si | no |
| 0x001AC2A0 | (sin nombre) | - | si | no |
| 0x001AC300 | (sin nombre) | - | si | no |
| 0x001AC4B0 | (sin nombre) | - | si | no |
| 0x001AC670 | (sin nombre) | - | si | no |
| 0x001ACCF0 | (sin nombre) | - | si | no |
| 0x001AD0B0 | (sin nombre) | - | si | no |
| 0x001ADD50 | (sin nombre) | - | si | no |
| 0x001AF5B0 | random_next_mt19937_001AF5B0 | alta | no | no |
| 0x001AFAD0 | random_seed_mt19937_001AFAD0 | alta | no | no |
| 0x001AFFD0 | (sin nombre) | - | si | no |
| 0x001B0DF0 | (sin nombre) | - | si | no |
| 0x001B3960 | (sin nombre) | - | si | no |
| 0x001B3C60 | (sin nombre) | - | si | no |
| 0x001B5FD0 | (sin nombre) | - | si | no |
| 0x001B64E0 | (sin nombre) | - | si | no |
| 0x001B65B0 | (sin nombre) | - | si | no |
| 0x001B6680 | (sin nombre) | - | si | no |
| 0x001B6F00 | (sin nombre) | - | si | no |
| 0x001B7670 | (sin nombre) | - | si | no |
| 0x001B7A40 | (sin nombre) | - | si | no |
| 0x001B8290 | (sin nombre) | - | si | no |
| 0x001B8B80 | (sin nombre) | - | si | no |
| 0x001BE290 | scene_player_load_script_001BE290 | alta | no | no |
| 0x001BE3B0 | scene_player_reset_001BE3B0 | media | no | no |
| 0x001BE640 | scene_player_load_text_001BE640 | alta | no | no |
| 0x001BED40 | scene_player_construct_001BED40 | alta | no | no |
| 0x001BF340 | (sin nombre) | - | si | no |
| 0x001BFEB0 | (sin nombre) | - | si | no |
| 0x001C0020 | (sin nombre) | - | si | no |
| 0x001C1410 | scene_command_2A_001C1410 | alta | no | no |
| 0x001C1650 | scene_command_29_001C1650 | alta | no | no |
| 0x001C16D0 | scene_command_28_001C16D0 | alta | no | no |
| 0x001C1750 | scene_command_27_001C1750 | alta | no | no |
| 0x001C19F0 | scene_command_26_001C19F0 | alta | no | no |
| 0x001C1B20 | scene_command_25_page_duration_001C1B20 | alta | no | no |
| 0x001C1B30 | scene_command_24_stop_sound_effect_001C1B30 | alta | no | no |
| 0x001C1B90 | scene_command_23_voice_volume_001C1B90 | alta | no | no |
| 0x001C1BE0 | scene_command_22_music_volume_001C1BE0 | alta | no | no |
| 0x001C1C30 | scene_command_21_001C1C30 | alta | no | no |
| 0x001C1C80 | scene_command_20_001C1C80 | alta | no | no |
| 0x001C1D10 | scene_command_1F_001C1D10 | alta | no | no |
| 0x001C1D50 | scene_command_1E_001C1D50 | alta | no | no |
| 0x001C1DA0 | scene_command_1D_no_effect_001C1DA0 | alta | no | no |
| 0x001C1DB0 | scene_command_1C_001C1DB0 | alta | si | no |
| 0x001C2150 | scene_command_1B_page_background_color_001C2150 | alta | no | no |
| 0x001C2800 | scene_command_1A_001C2800 | alta | si | no |
| 0x001C2F10 | scene_command_19_stop_music_001C2F10 | alta | no | no |
| 0x001C2FC0 | scene_command_18_play_music_001C2FC0 | alta | no | no |
| 0x001C30A0 | scene_command_17_fade_image_alpha_001C30A0 | alta | no | no |
| 0x001C3190 | scene_command_15_play_voice_001C3190 | alta | no | no |
| 0x001C3490 | scene_command_14_play_sound_effect_001C3490 | alta | no | no |
| 0x001C3560 | scene_command_13_load_sound_bank_001C3560 | alta | no | no |
| 0x001C35E0 | scene_command_12_clear_text_001C35E0 | alta | no | no |
| 0x001C3600 | scene_command_11_show_text_line_001C3600 | alta | no | no |
| 0x001C3660 | scene_command_10_text_rect_001C3660 | alta | no | no |
| 0x001C3780 | scene_command_0F_load_text_001C3780 | alta | no | no |
| 0x001C3860 | scene_command_0E_rotate_image_001C3860 | alta | no | no |
| 0x001C39E0 | scene_command_0D_scale_image_001C39E0 | alta | no | no |
| 0x001C3B90 | scene_command_0C_move_image_001C3B90 | alta | no | no |
| 0x001C3D40 | scene_command_0B_free_image_001C3D40 | alta | no | no |
| 0x001C3D90 | scene_command_0A_show_image_001C3D90 | alta | no | no |
| 0x001C3F70 | scene_command_09_001C3F70 | alta | no | no |
| 0x001C40D0 | scene_command_08_place_image_001C40D0 | alta | no | no |
| 0x001C4270 | scene_command_07_load_image_001C4270 | alta | no | no |
| 0x001C4530 | scene_command_16_001C4530 | alta | no | no |
| 0x001C4540 | scene_command_06_close_page_001C4540 | alta | no | no |
| 0x001C46B0 | scene_command_05_001C46B0 | alta | no | no |
| 0x001C4840 | scene_command_04_001C4840 | alta | no | no |
| 0x001C4A00 | scene_command_03_001C4A00 | alta | no | no |
| 0x001C4D30 | scene_command_02_show_page_001C4D30 | alta | no | no |
| 0x001C54C0 | scene_command_01_page_quad_001C54C0 | alta | no | no |
| 0x001C5960 | scene_command_00_create_page_001C5960 | alta | no | no |
| 0x001C6080 | hud_create_clock_001C6080 | alta | no | no |
| 0x001C6180 | hud_create_life_bar_001C6180 | alta | no | no |
| 0x001C62B0 | hud_load_texture_001C62B0 | media | no | no |
| 0x001C6410 | hud_unpack_if_compressed_001C6410 | alta | no | no |
| 0x001C6500 | hud_request_file_001C6500 | alta | no | no |
| 0x001C6550 | hud_files_are_loading_001C6550 | alta | no | no |
| 0x001C6600 | hud_request_gauge_files_001C6600 | alta | no | no |
| 0x001C66C0 | hud_allocate_file_requests_001C66C0 | alta | no | no |
| 0x001C6790 | hud_clock_update_digits_001C6790 | alta | no | no |
| 0x001C6D00 | hud_clock_expired_001C6D00 | media | no | no |
| 0x001C6D50 | hud_clock_place_hidden_001C6D50 | media | no | no |
| 0x001C6E30 | hud_clock_construct_001C6E30 | alta | no | no |
| 0x001C7100 | hud_voice_sequence_update_001C7100 | media | no | no |
| 0x001C7A30 | hud_life_bar_update_001C7A30 | alta | no | no |
| 0x001C8330 | hud_update_hp_bar_001C8330 | media | si | no |
| 0x001C9000 | hud_life_bar_set_life_001C9000 | alta | no | no |
| 0x001C90C0 | (sin nombre) | - | si | no |
| 0x001C9CF0 | (sin nombre) | - | si | no |
| 0x001CC060 | (sin nombre) | - | si | no |
| 0x001CC8C0 | sound_bank_play_001CC8C0 | media | no | no |
| 0x001CCC70 | sound_load_ssd_modules_001CCC70 | alta | no | no |
| 0x001CCEB0 | sound_bank_destruct_001CCEB0 | media | no | no |
| 0x001CCFA0 | sound_bank_construct_001CCFA0 | media | no | no |
| 0x001CE8B0 | stream_player_set_volume_001CE8B0 | alta | no | no |
| 0x001CEAA0 | stream_player_play_file_001CEAA0 | alta | no | no |
| 0x001CEE00 | stream_voice_stop_001CEE00 | media | no | no |
| 0x001CF210 | stream_voice_release_if_finished_001CF210 | alta | no | no |
| 0x001CF640 | stream_voice_start_001CF640 | media | no | no |
| 0x001D0700 | (sin nombre) | - | si | no |
| 0x001D1880 | (sin nombre) | - | si | no |
| 0x001D2980 | (sin nombre) | - | si | no |
| 0x001D5EB0 | (sin nombre) | - | si | no |
| 0x001D7190 | (sin nombre) | - | si | no |
| 0x001D79B0 | vec3_copy_w0_001D79B0 | alta | si | no |
| 0x001D7BA0 | (sin nombre) | - | si | no |
| 0x001D7FA0 | (sin nombre) | - | si | no |
| 0x001D8530 | (sin nombre) | - | si | no |
| 0x001D8580 | (sin nombre) | - | si | no |
| 0x001D8620 | bba_variant_count_001D8620 | alta | no | no |
| 0x001D88C0 | (sin nombre) | - | si | no |
| 0x001D8D50 | scene_script_read_command_001D8D50 | alta | no | no |
| 0x001D9090 | scene_script_read_argument_001D9090 | alta | no | no |
| 0x001DAED0 | particles2d_update_001DAED0 | media | no | no |
| 0x001DB070 | particles2d_construct_001DB070 | media | no | no |
| 0x001DB290 | (sin nombre) | - | si | no |
| 0x001DB5B0 | (sin nombre) | - | si | no |
| 0x001DB870 | (sin nombre) | - | si | no |
| 0x001DC2D0 | (sin nombre) | - | si | no |
| 0x001DCBE0 | (sin nombre) | - | si | no |
| 0x001DDE70 | (sin nombre) | - | si | no |
| 0x001DE0F0 | (sin nombre) | - | si | no |
| 0x001DE630 | (sin nombre) | - | si | no |
| 0x001DED50 | (sin nombre) | - | si | no |
| 0x001DF450 | (sin nombre) | - | si | no |
| 0x001DF750 | (sin nombre) | - | si | no |
| 0x001DFAC0 | (sin nombre) | - | si | no |
| 0x001DFD20 | (sin nombre) | - | si | no |
| 0x001E0320 | (sin nombre) | - | si | no |
| 0x001E1080 | (sin nombre) | - | si | no |
| 0x001E19E0 | (sin nombre) | - | si | no |
| 0x001E1E50 | (sin nombre) | - | si | no |
| 0x001E2050 | (sin nombre) | - | si | no |
| 0x001E20E0 | (sin nombre) | - | si | no |
| 0x001E2440 | (sin nombre) | - | si | no |
| 0x001E24E0 | (sin nombre) | - | si | no |
| 0x001E2660 | (sin nombre) | - | si | no |
| 0x001E2E90 | (sin nombre) | - | si | no |
| 0x001E3D70 | (sin nombre) | - | si | no |
| 0x001E4230 | (sin nombre) | - | si | no |
| 0x001E4330 | (sin nombre) | - | si | no |
| 0x001E4370 | (sin nombre) | - | si | no |
| 0x001E48A0 | (sin nombre) | - | si | no |
| 0x001E49C0 | (sin nombre) | - | si | no |
| 0x001E4E00 | (sin nombre) | - | si | no |
| 0x001E5470 | (sin nombre) | - | si | no |
| 0x001E5500 | (sin nombre) | - | si | no |
| 0x001E5C10 | (sin nombre) | - | si | no |
| 0x001E6140 | (sin nombre) | - | si | no |
| 0x001E6190 | (sin nombre) | - | si | no |
| 0x001E69D0 | (sin nombre) | - | si | no |
| 0x001E6D10 | (sin nombre) | - | si | no |
| 0x001E6DA0 | (sin nombre) | - | si | no |
| 0x001E6EA0 | (sin nombre) | - | si | no |
| 0x001E7250 | (sin nombre) | - | si | no |
| 0x001E7470 | (sin nombre) | - | si | no |
| 0x001E7E20 | (sin nombre) | - | si | no |
| 0x001E8180 | (sin nombre) | - | si | no |
| 0x001E8430 | (sin nombre) | - | si | no |
| 0x001E8820 | (sin nombre) | - | si | no |
| 0x001E8940 | (sin nombre) | - | si | no |
| 0x001E8F10 | (sin nombre) | - | si | no |
| 0x001E94D0 | (sin nombre) | - | si | no |
| 0x001EA770 | (sin nombre) | - | si | no |
| 0x001EA850 | (sin nombre) | - | si | no |
| 0x001EABC0 | (sin nombre) | - | si | no |
| 0x001EAFF0 | (sin nombre) | - | si | no |
| 0x001EB330 | (sin nombre) | - | si | no |
| 0x001EC040 | (sin nombre) | - | si | no |
| 0x001EC460 | (sin nombre) | - | si | no |
| 0x001ECDE0 | (sin nombre) | - | si | no |
| 0x001ED290 | (sin nombre) | - | si | no |
| 0x001ED520 | (sin nombre) | - | si | no |
| 0x001ED950 | (sin nombre) | - | si | no |
| 0x001EDB70 | (sin nombre) | - | si | no |
| 0x001EDDA0 | (sin nombre) | - | si | no |
| 0x001EE070 | (sin nombre) | - | si | no |
| 0x001EE220 | (sin nombre) | - | si | no |
| 0x001EE410 | (sin nombre) | - | si | no |
| 0x001EE5E0 | (sin nombre) | - | si | no |
| 0x001EE710 | (sin nombre) | - | si | no |
| 0x001EE7F0 | (sin nombre) | - | si | no |
| 0x001EEA10 | (sin nombre) | - | si | no |
| 0x001EEB50 | (sin nombre) | - | si | no |
| 0x001EF980 | (sin nombre) | - | si | no |
| 0x001EFD40 | (sin nombre) | - | si | no |
| 0x001F1230 | (sin nombre) | - | si | no |
| 0x001F1DE0 | (sin nombre) | - | si | no |
| 0x001F22E0 | (sin nombre) | - | si | no |
| 0x001F32D0 | (sin nombre) | - | si | no |
| 0x001F38A0 | (sin nombre) | - | si | no |
| 0x001F4510 | (sin nombre) | - | si | no |
| 0x001F4850 | (sin nombre) | - | si | no |
| 0x001F4AF0 | (sin nombre) | - | si | no |
| 0x001F4C70 | (sin nombre) | - | si | no |
| 0x001F5450 | (sin nombre) | - | si | no |
| 0x001F5CF0 | (sin nombre) | - | si | no |
| 0x001F6480 | (sin nombre) | - | si | no |
| 0x001F9860 | (sin nombre) | - | si | no |
| 0x001FA1A0 | character_create_by_number_001FA1A0 | media | no | no |
| 0x001FB110 | (sin nombre) | - | si | no |
| 0x001FB670 | (sin nombre) | - | si | no |
| 0x001FBFB0 | (sin nombre) | - | si | no |
| 0x001FC260 | (sin nombre) | - | si | no |
| 0x001FC400 | (sin nombre) | - | si | no |
| 0x001FD020 | (sin nombre) | - | si | no |
| 0x001FD0B0 | vec4_copy_001FD0B0 | alta | si | no |
| 0x001FD0E0 | (sin nombre) | - | si | no |
| 0x001FD1A0 | (sin nombre) | - | si | no |
| 0x001FD4A0 | (sin nombre) | - | si | no |
| 0x001FD7B0 | (sin nombre) | - | si | no |
| 0x001FD810 | (sin nombre) | - | si | no |
| 0x001FDF50 | (sin nombre) | - | si | no |
| 0x001FE260 | (sin nombre) | - | si | no |
| 0x001FED00 | (sin nombre) | - | si | no |
| 0x001FF070 | (sin nombre) | - | si | no |
| 0x001FF5B0 | (sin nombre) | - | si | no |
| 0x001FF7B0 | (sin nombre) | - | si | no |
| 0x001FF8C0 | (sin nombre) | - | si | no |
| 0x001FFA60 | (sin nombre) | - | si | no |
| 0x00200260 | (sin nombre) | - | si | no |
| 0x002002B0 | (sin nombre) | - | si | no |
| 0x00200490 | (sin nombre) | - | si | no |
| 0x00200650 | (sin nombre) | - | si | no |
| 0x00200BE0 | (sin nombre) | - | si | no |
| 0x00201160 | (sin nombre) | - | si | no |
| 0x00201720 | (sin nombre) | - | si | no |
| 0x00202130 | (sin nombre) | - | si | no |
| 0x002022E0 | (sin nombre) | - | si | no |
| 0x00202760 | (sin nombre) | - | si | no |
| 0x002029A0 | (sin nombre) | - | si | no |
| 0x00202BA0 | (sin nombre) | - | si | no |
| 0x00203100 | (sin nombre) | - | si | no |
| 0x00203620 | (sin nombre) | - | si | no |
| 0x00203B10 | (sin nombre) | - | si | no |
| 0x00203FE0 | (sin nombre) | - | si | no |
| 0x00204660 | (sin nombre) | - | si | no |
| 0x00204710 | (sin nombre) | - | si | no |
| 0x002047A0 | (sin nombre) | - | si | no |
| 0x00204CA0 | (sin nombre) | - | si | no |
| 0x00204EE0 | (sin nombre) | - | si | no |
| 0x00204F80 | (sin nombre) | - | si | no |
| 0x002052A0 | (sin nombre) | - | si | no |
| 0x00205660 | (sin nombre) | - | si | no |
| 0x00205770 | (sin nombre) | - | si | no |
| 0x00205950 | (sin nombre) | - | si | no |
| 0x00205C60 | (sin nombre) | - | si | no |
| 0x002060A0 | (sin nombre) | - | si | no |
| 0x002067D0 | (sin nombre) | - | si | no |
| 0x002073D0 | (sin nombre) | - | si | no |
| 0x00207CC0 | (sin nombre) | - | si | no |
| 0x00208B50 | (sin nombre) | - | si | no |
| 0x00208FA0 | (sin nombre) | - | si | no |
| 0x002099B0 | (sin nombre) | - | si | no |
| 0x0020A280 | (sin nombre) | - | si | no |
| 0x0020A910 | (sin nombre) | - | si | no |
| 0x0020A9B0 | (sin nombre) | - | si | no |
| 0x0020AC40 | (sin nombre) | - | si | no |
| 0x0020B2A0 | (sin nombre) | - | si | no |
| 0x0020B720 | (sin nombre) | - | si | no |
| 0x0020B810 | (sin nombre) | - | si | no |
| 0x0020BAE0 | (sin nombre) | - | si | no |
| 0x0020BBF0 | (sin nombre) | - | si | no |
| 0x0020C020 | (sin nombre) | - | si | no |
| 0x0020C370 | (sin nombre) | - | si | no |
| 0x0020C520 | (sin nombre) | - | si | no |
| 0x0020CC70 | (sin nombre) | - | si | no |
| 0x0020D540 | (sin nombre) | - | si | no |
| 0x0020DF90 | (sin nombre) | - | si | no |
| 0x0020E350 | (sin nombre) | - | si | no |
| 0x0020E5C0 | (sin nombre) | - | si | no |
| 0x0020E730 | (sin nombre) | - | si | no |
| 0x0020EAE0 | (sin nombre) | - | si | no |
| 0x0020ECB0 | (sin nombre) | - | si | no |
| 0x0020F020 | (sin nombre) | - | si | no |
| 0x0020F810 | (sin nombre) | - | si | no |
| 0x0020FFA0 | (sin nombre) | - | si | no |
| 0x00210140 | (sin nombre) | - | si | no |
| 0x002103D0 | (sin nombre) | - | si | no |
| 0x00210AC0 | (sin nombre) | - | si | no |
| 0x00211000 | (sin nombre) | - | si | no |
| 0x002110A0 | (sin nombre) | - | si | no |
| 0x002112A0 | (sin nombre) | - | si | no |
| 0x00211420 | (sin nombre) | - | si | no |
| 0x00211770 | (sin nombre) | - | si | no |
| 0x00212020 | (sin nombre) | - | si | no |
| 0x00212620 | (sin nombre) | - | si | no |
| 0x00212850 | (sin nombre) | - | si | no |
| 0x00212BF0 | (sin nombre) | - | si | no |
| 0x00212DC0 | (sin nombre) | - | si | no |
| 0x002134D0 | (sin nombre) | - | si | no |
| 0x00213A00 | (sin nombre) | - | si | no |
| 0x00213FB0 | (sin nombre) | - | si | no |
| 0x00214660 | (sin nombre) | - | si | no |
| 0x00214800 | (sin nombre) | - | si | no |
| 0x00214920 | (sin nombre) | - | si | no |
| 0x00214C30 | (sin nombre) | - | si | no |
| 0x00215150 | (sin nombre) | - | si | no |
| 0x00215310 | (sin nombre) | - | si | no |
| 0x00215530 | (sin nombre) | - | si | no |
| 0x00215AA0 | (sin nombre) | - | si | no |
| 0x00216430 | (sin nombre) | - | si | no |
| 0x00216910 | (sin nombre) | - | si | no |
| 0x00216DF0 | (sin nombre) | - | si | no |
| 0x002171A0 | (sin nombre) | - | si | no |
| 0x00217410 | (sin nombre) | - | si | no |
| 0x00217940 | (sin nombre) | - | si | no |
| 0x002182F0 | (sin nombre) | - | si | no |
| 0x00218BB0 | (sin nombre) | - | si | no |
| 0x00218F50 | (sin nombre) | - | si | no |
| 0x00219150 | (sin nombre) | - | si | no |
| 0x00219990 | (sin nombre) | - | si | no |
| 0x0021A3A0 | (sin nombre) | - | si | no |
| 0x0021A770 | (sin nombre) | - | si | no |
| 0x0021AA30 | (sin nombre) | - | si | no |
| 0x0021ADF0 | (sin nombre) | - | si | no |
| 0x0021B500 | (sin nombre) | - | si | no |
| 0x0021B690 | (sin nombre) | - | si | no |
| 0x0021B8D0 | (sin nombre) | - | si | no |
| 0x0021BF40 | (sin nombre) | - | si | no |
| 0x0021BF90 | (sin nombre) | - | si | no |
| 0x0021C020 | (sin nombre) | - | si | no |
| 0x0021C680 | (sin nombre) | - | si | no |
| 0x0021C6F0 | (sin nombre) | - | si | no |
| 0x0021C7E0 | (sin nombre) | - | si | no |
| 0x0021D130 | (sin nombre) | - | si | no |
| 0x0021D1D0 | (sin nombre) | - | si | no |
| 0x0021D450 | (sin nombre) | - | si | no |
| 0x0021DAF0 | (sin nombre) | - | si | no |
| 0x0021DEF0 | (sin nombre) | - | si | no |
| 0x0021E2A0 | (sin nombre) | - | si | no |
| 0x0021E2F0 | (sin nombre) | - | si | no |
| 0x0021E380 | (sin nombre) | - | si | no |
| 0x0021E5C0 | (sin nombre) | - | si | no |
| 0x0021E9B0 | (sin nombre) | - | si | no |
| 0x0021F580 | sound_bank_play_at_0021F580 | alta | no | no |
| 0x0021FC10 | (sin nombre) | - | si | no |
| 0x00220080 | (sin nombre) | - | si | no |
| 0x002202F0 | (sin nombre) | - | si | no |
| 0x00220630 | (sin nombre) | - | si | no |
| 0x00220B40 | (sin nombre) | - | si | no |
| 0x00220CA0 | (sin nombre) | - | si | no |
| 0x00222A30 | thousand_day_war_construct_00222A30 | alta | no | no |
| 0x00223550 | color_animation_reset_00223550 | alta | no | no |
| 0x00223580 | color_animation_update_00223580 | alta | no | no |
| 0x002238E0 | color_animation_stop_002238E0 | alta | no | no |
| 0x00224670 | (sin nombre) | - | si | no |
| 0x00224E90 | (sin nombre) | - | si | no |
| 0x00225B70 | (sin nombre) | - | si | no |
| 0x00225CA0 | (sin nombre) | - | si | no |
| 0x002263E0 | (sin nombre) | - | si | no |
| 0x002264D0 | (sin nombre) | - | si | no |
| 0x00227250 | (sin nombre) | - | si | no |
| 0x00227B80 | (sin nombre) | - | si | no |
| 0x00228220 | (sin nombre) | - | si | no |
| 0x00228310 | (sin nombre) | - | si | no |
| 0x00228B50 | (sin nombre) | - | si | no |
| 0x00228E40 | (sin nombre) | - | si | no |
| 0x00228F30 | (sin nombre) | - | si | no |
| 0x00229640 | (sin nombre) | - | si | no |
| 0x00229740 | (sin nombre) | - | si | no |
| 0x00229840 | (sin nombre) | - | si | no |
| 0x00229DC0 | (sin nombre) | - | si | no |
| 0x0022A290 | (sin nombre) | - | si | no |
| 0x0022A790 | (sin nombre) | - | si | no |
| 0x0022B260 | (sin nombre) | - | si | no |
| 0x0022B640 | (sin nombre) | - | si | no |
| 0x0022BCE0 | (sin nombre) | - | si | no |
| 0x0022BFC0 | (sin nombre) | - | si | no |
| 0x0022C8B0 | (sin nombre) | - | si | no |
| 0x0022CD00 | (sin nombre) | - | si | no |
| 0x0022D250 | (sin nombre) | - | si | no |
| 0x0022D5B0 | (sin nombre) | - | si | no |
| 0x0022DC30 | (sin nombre) | - | si | no |
| 0x0022E3C0 | (sin nombre) | - | si | no |
| 0x0022E7E0 | (sin nombre) | - | si | no |
| 0x0022EF60 | (sin nombre) | - | si | no |
| 0x0022F010 | (sin nombre) | - | si | no |
| 0x0022F2C0 | (sin nombre) | - | si | no |
| 0x0022F590 | (sin nombre) | - | si | no |
| 0x0022FEB0 | (sin nombre) | - | si | no |
| 0x00230150 | (sin nombre) | - | si | no |
| 0x00230610 | (sin nombre) | - | si | no |
| 0x00231260 | (sin nombre) | - | si | no |
| 0x00231D50 | (sin nombre) | - | si | no |
| 0x00232150 | (sin nombre) | - | si | no |
| 0x00232480 | (sin nombre) | - | si | no |
| 0x00232990 | (sin nombre) | - | si | no |
| 0x00233060 | (sin nombre) | - | si | no |
| 0x002331A0 | (sin nombre) | - | si | no |
| 0x00233760 | (sin nombre) | - | si | no |
| 0x00233ED0 | (sin nombre) | - | si | no |
| 0x00234040 | (sin nombre) | - | si | no |
| 0x00235AF0 | (sin nombre) | - | si | no |
| 0x00235C30 | (sin nombre) | - | si | no |
| 0x00255B20 | menu_list_construct_00255B20 | media | no | no |
| 0x00255CC0 | menu_list_update_00255CC0 | alta | si | no |
| 0x00256830 | list_window_up_00256830 | alta | no | no |
| 0x002568F0 | list_window_down_002568F0 | alta | no | no |
| 0x002569B0 | list_window_visible_count_002569B0 | alta | no | no |
| 0x002569C0 | list_window_first_visible_002569C0 | alta | no | no |
| 0x002569D0 | (sin nombre) | - | si | no |
| 0x002582C0 | (sin nombre) | - | si | no |
| 0x00258A80 | (sin nombre) | - | si | no |
| 0x0025AE20 | vec4_copy_0025AE20 | alta | si | no |
| 0x0025B4B0 | set_vec4_0_then_call_0025B4B0 | alta | si | no |
| 0x0025BFC0 | (sin nombre) | - | si | no |
| 0x0025C270 | (sin nombre) | - | si | no |
| 0x0025C320 | (sin nombre) | - | si | no |
| 0x0025C780 | (sin nombre) | - | si | no |
| 0x0025CE00 | (sin nombre) | - | si | no |
| 0x00262A50 | (sin nombre) | - | si | no |
| 0x002636E0 | (sin nombre) | - | si | no |
| 0x002644D0 | (sin nombre) | - | si | no |
| 0x00264850 | (sin nombre) | - | si | no |
| 0x00264FA0 | (sin nombre) | - | si | no |
| 0x00267310 | (sin nombre) | - | si | no |
| 0x00268230 | title_menu_load_files_00268230 | alta | no | no |
| 0x00268820 | (sin nombre) | - | si | no |
| 0x00269810 | (sin nombre) | - | si | no |
| 0x00269D80 | (sin nombre) | - | si | no |
| 0x0026A1C0 | (sin nombre) | - | si | no |
| 0x0026AC50 | (sin nombre) | - | si | no |
| 0x0026BC90 | (sin nombre) | - | si | no |
| 0x0026CAB0 | (sin nombre) | - | si | no |
| 0x0026D000 | (sin nombre) | - | si | no |
| 0x0026DCA0 | (sin nombre) | - | si | no |
| 0x0026E6D0 | (sin nombre) | - | si | no |
| 0x0026EE90 | (sin nombre) | - | si | no |
| 0x0026EFA0 | (sin nombre) | - | si | no |
| 0x00271360 | title_screen_construct_00271360 | alta | no | no |
| 0x00274290 | adx_cache_open_00274290 | media | no | no |
| 0x00274490 | main_loop_run_00274490 | media | no | no |
| 0x00274C80 | tim2_check_header_00274C80 | alta | no | no |
| 0x00274EF0 | (sin nombre) | - | si | no |
| 0x002750C0 | (sin nombre) | - | si | no |
| 0x00275530 | (sin nombre) | - | si | no |
| 0x002755E0 | (sin nombre) | - | si | no |
| 0x002760C0 | (sin nombre) | - | si | no |
| 0x002768F0 | match_state_12_continue_002768F0 | alta | no | no |
| 0x00276D50 | match_after_result_00276D50 | alta | no | no |
| 0x00276E20 | match_state_09_win_or_lose_00276E20 | alta | no | no |
| 0x00277230 | match_state_07_round_end_00277230 | alta | no | no |
| 0x00277400 | match_state_06_fight_00277400 | alta | no | no |
| 0x00277F60 | match_state_05_entrance_00277F60 | alta | no | no |
| 0x002783C0 | match_state_04_prepare_round_002783C0 | alta | no | no |
| 0x00278730 | match_state_03_presentation_00278730 | alta | si | no |
| 0x00278E90 | match_state_02_00278E90 | media | no | no |
| 0x002791C0 | match_state_01_load_002791C0 | alta | no | no |
| 0x00279A20 | match_state_00_create_battle_00279A20 | alta | no | no |
| 0x00279C50 | match_update_00279C50 | alta | no | no |
| 0x00279EF0 | match_check_round_end_00279EF0 | alta | no | no |
| 0x0027A860 | (sin nombre) | - | si | no |
| 0x0027AEB0 | match_copy_settings_0027AEB0 | alta | no | no |
| 0x0027B290 | (sin nombre) | - | si | no |
| 0x0027B330 | match_construct_0027B330 | alta | no | no |
| 0x0027B7C0 | (sin nombre) | - | si | no |
| 0x0027B8A0 | (sin nombre) | - | si | no |
| 0x0027B9C0 | (sin nombre) | - | si | no |
| 0x0027BA70 | (sin nombre) | - | si | no |
| 0x0027BCB0 | battle_phase_run_end_talk_0027BCB0 | alta | no | no |
| 0x0027C070 | battle_phase_event_script_0027C070 | media | si | no |
| 0x0027C5A0 | battle_start_run_end_phase_0027C5A0 | alta | si | no |
| 0x0027C610 | battle_start_run_intro_phase_0027C610 | alta | no | no |
| 0x0027C640 | battle_phase_win_lose_scene_0027C640 | alta | si | no |
| 0x0027D250 | battle_set_winner_and_loser_0027D250 | alta | si | no |
| 0x0027D300 | battle_phase_reborn_scene_0027D300 | media | si | no |
| 0x0027DBF0 | (sin nombre) | - | si | no |
| 0x0027DDB0 | battle_start_reborn_scene_0027DDB0 | media | no | no |
| 0x0027E360 | battle_phase_bba_scene_0027E360 | alta | si | no |
| 0x0027F5B0 | (sin nombre) | - | si | no |
| 0x0027F7B0 | battle_start_bba_scene_0027F7B0 | alta | no | no |
| 0x0027FF80 | (sin nombre) | - | si | no |
| 0x00280420 | (sin nombre) | - | si | no |
| 0x00280CF0 | (sin nombre) | - | si | no |
| 0x00280E30 | (sin nombre) | - | si | no |
| 0x00280F90 | (sin nombre) | - | si | no |
| 0x00281080 | battle_check_bba_hits_00281080 | alta | no | no |
| 0x00281200 | battle_update_00281200 | alta | si | no |
| 0x00281640 | battle_dispatch_phase_00281640 | alta | no | no |
| 0x00283680 | (sin nombre) | - | si | no |
| 0x00283900 | (sin nombre) | - | si | no |
| 0x00283F30 | (sin nombre) | - | si | no |
| 0x00283FA0 | (sin nombre) | - | si | no |
| 0x00284780 | (sin nombre) | - | si | no |
| 0x00284940 | (sin nombre) | - | si | no |
| 0x00284BA0 | fight_camera_mode_10_00284BA0 | alta | si | no |
| 0x00284E50 | fight_camera_start_mode_10_00284E50 | alta | no | no |
| 0x00284EF0 | fight_camera_mode_08_gauge_full_00284EF0 | alta | si | no |
| 0x00285340 | fight_camera_start_gauge_full_00285340 | alta | si | no |
| 0x00285470 | fight_camera_mode_06_bba_00285470 | alta | si | no |
| 0x00285FE0 | fight_camera_start_bba_00285FE0 | alta | no | no |
| 0x002860B0 | fight_camera_mode_05_002860B0 | alta | si | no |
| 0x00286490 | (sin nombre) | - | si | no |
| 0x002868F0 | fight_camera_mode_04_pair_002868F0 | alta | si | no |
| 0x002873A0 | (sin nombre) | - | si | no |
| 0x00287B50 | fight_camera_follow_pair_00287B50 | alta | si | no |
| 0x00287CF0 | (sin nombre) | - | si | no |
| 0x00287D60 | fight_camera_mode_03_single_00287D60 | alta | no | no |
| 0x00288000 | (sin nombre) | - | si | no |
| 0x002883E0 | fight_camera_follow_single_002883E0 | alta | si | no |
| 0x002884B0 | fight_camera_mode_02_002884B0 | alta | si | no |
| 0x002886C0 | (sin nombre) | - | si | no |
| 0x002888E0 | (sin nombre) | - | si | no |
| 0x00288A80 | fight_camera_start_mode_02_00288A80 | alta | no | no |
| 0x00288B20 | fight_camera_reset_00288B20 | alta | no | no |
| 0x00288BA0 | fight_camera_return_to_follow_00288BA0 | alta | no | no |
| 0x00288C00 | fight_camera_commit_00288C00 | alta | si | no |
| 0x00288D20 | fight_camera_stop_shake_00288D20 | alta | no | no |
| 0x00288D30 | fight_camera_shake_00288D30 | alta | no | no |
| 0x00288D40 | fight_camera_avoid_stage_00288D40 | media | si | no |
| 0x00288F70 | fight_camera_fade_blockers_00288F70 | media | si | no |
| 0x00289400 | (sin nombre) | - | si | no |
| 0x00289550 | fight_camera_dispatch_mode_00289550 | alta | no | no |
| 0x002896C0 | fight_camera_update_002896C0 | alta | si | no |
| 0x002897B0 | fight_camera_commit_still_002897B0 | alta | si | no |
| 0x002897F0 | fight_camera_set_mode_002897F0 | alta | no | no |
| 0x00289870 | (sin nombre) | - | si | no |
| 0x00289E20 | team_update_motion_00289E20 | alta | no | no |
| 0x0028A210 | (sin nombre) | - | si | no |
| 0x0028A2F0 | (sin nombre) | - | si | no |
| 0x0028A510 | team_get_fighter_0028A510 | alta | no | no |
| 0x0028A550 | team_get_fighter_raw_0028A550 | alta | no | no |
| 0x0028ABE0 | (sin nombre) | - | si | no |
| 0x0028AE40 | (sin nombre) | - | si | no |
| 0x0028BF00 | (sin nombre) | - | si | no |
| 0x0028C0F0 | (sin nombre) | - | si | no |
| 0x0028C310 | (sin nombre) | - | si | no |
| 0x0028C540 | (sin nombre) | - | si | no |
| 0x0028C6C0 | (sin nombre) | - | si | no |
| 0x0028C7E0 | (sin nombre) | - | si | no |
| 0x0028C910 | (sin nombre) | - | si | no |
| 0x0028D450 | (sin nombre) | - | si | no |
| 0x0028D570 | (sin nombre) | - | si | no |
| 0x0028D730 | (sin nombre) | - | si | no |
| 0x0028DD80 | (sin nombre) | - | si | no |
| 0x0028DE40 | (sin nombre) | - | si | no |
| 0x0028DF30 | (sin nombre) | - | si | no |
| 0x0028E3B0 | (sin nombre) | - | si | no |
| 0x0028E480 | (sin nombre) | - | si | no |
| 0x0028FEC0 | battle_reserve_objects_0028FEC0 | alta | no | no |
| 0x00292800 | (sin nombre) | - | si | no |
| 0x002928E0 | (sin nombre) | - | si | no |
| 0x002929E0 | (sin nombre) | - | si | no |
| 0x00292B30 | fighter_update_bba_0800_00292B30 | alta | no | no |
| 0x00292B50 | fighter_enter_bba_0800_00292B50 | alta | no | no |
| 0x00292FF0 | fighter_update_scripted_0D03_00292FF0 | alta | si | no |
| 0x002931D0 | fighter_enter_scripted_0D03_002931D0 | alta | si | no |
| 0x002933E0 | fighter_update_scripted_0D02_002933E0 | alta | si | no |
| 0x00293830 | fighter_enter_scripted_0D02_00293830 | alta | si | no |
| 0x002938F0 | fighter_update_scripted_fall_0D01_002938F0 | alta | no | no |
| 0x00293980 | fighter_enter_scripted_fall_0D01_00293980 | alta | si | no |
| 0x00293A10 | fighter_enter_scripted_0D00_00293A10 | alta | si | no |
| 0x00293AA0 | fighter_update_follow_curve_0C00_00293AA0 | alta | si | no |
| 0x00293CD0 | fighter_enter_follow_curve_0C00_00293CD0 | alta | si | no |
| 0x00293DB0 | fighter_update_vanish_0B00_00293DB0 | media | no | no |
| 0x00293E80 | fighter_enter_vanish_0B00_00293E80 | media | no | no |
| 0x00294180 | fighter_enter_bba_scene_victim_0A01_00294180 | alta | no | no |
| 0x002941B0 | fighter_enter_bba_scene_attacker_0A00_002941B0 | alta | no | no |
| 0x002941E0 | fighter_update_revive_0901_002941E0 | media | si | no |
| 0x00294800 | fighter_enter_revive_0901_00294800 | media | si | no |
| 0x00294A50 | fighter_update_aura_0900_00294A50 | alta | si | no |
| 0x00295120 | fighter_enter_aura_0900_00295120 | alta | si | no |
| 0x00295270 | fighter_update_technique_0805_00295270 | alta | no | no |
| 0x002952F0 | fighter_update_technique_0804_002952F0 | alta | no | no |
| 0x00295370 | fighter_update_technique_0803_00295370 | alta | no | no |
| 0x00295420 | fighter_update_technique_0802_00295420 | alta | no | no |
| 0x002954A0 | fighter_update_technique_0801_002954A0 | alta | no | no |
| 0x00295510 | fighter_enter_technique_00295510 | alta | no | no |
| 0x00295710 | fighter_run_script_command_00295710 | alta | si | no |
| 0x00296E40 | fighter_update_attack_0200_00296E40 | alta | no | no |
| 0x00296E60 | fighter_enter_attack_0200_00296E60 | alta | no | no |
| 0x00296FE0 | fighter_update_get_up_00296FE0 | alta | no | no |
| 0x00297160 | fighter_update_lying_00297160 | alta | si | no |
| 0x002973B0 | fighter_enter_lying_0601_002973B0 | alta | no | no |
| 0x00297420 | fighter_enter_lying_0600_00297420 | alta | no | no |
| 0x00297490 | fighter_update_ground_hit_00297490 | alta | no | no |
| 0x00297550 | fighter_enter_ground_hit_0504_00297550 | alta | no | no |
| 0x00297640 | fighter_enter_ground_hit_0502_00297640 | alta | si | no |
| 0x00297740 | fighter_enter_ground_hit_0501_00297740 | alta | no | no |
| 0x00297840 | fighter_enter_ground_hit_0500_00297840 | alta | no | no |
| 0x00297CB0 | (sin nombre) | - | si | no |
| 0x00297D00 | (sin nombre) | - | si | no |
| 0x00297DE0 | fighter_update_ground_recovery_0411_00297DE0 | alta | no | no |
| 0x00297E70 | fighter_update_ground_recovery_0410_00297E70 | alta | no | no |
| 0x00297F00 | fighter_enter_ground_recovery_0411_00297F00 | alta | no | no |
| 0x00298000 | fighter_enter_ground_recovery_0410_00298000 | alta | no | no |
| 0x00298100 | fighter_try_ground_recovery_00298100 | alta | no | no |
| 0x002981F0 | fighter_update_airborne_040A_002981F0 | alta | no | no |
| 0x00298420 | fighter_enter_airborne_040A_00298420 | alta | si | no |
| 0x00298500 | fighter_update_airborne_0409_00298500 | alta | no | no |
| 0x00298560 | fighter_update_airborne_0408_00298560 | alta | no | no |
| 0x00298670 | fighter_update_airborne_wall_hit_0403_00298670 | media | no | no |
| 0x00298750 | fighter_update_airborne_0407_00298750 | alta | no | no |
| 0x002987C0 | fighter_update_airborne_0405_002987C0 | alta | no | no |
| 0x00298820 | fighter_update_airborne_0404_00298820 | alta | no | no |
| 0x00298870 | fighter_update_airborne_0402_00298870 | alta | no | no |
| 0x002988E0 | fighter_update_airborne_0401_002988E0 | alta | no | no |
| 0x00298950 | fighter_update_airborne_0400_00298950 | alta | no | no |
| 0x002989C0 | fighter_airborne_fall_002989C0 | alta | no | no |
| 0x00298C10 | fighter_enter_airborne_wall_hit_0403_00298C10 | media | si | no |
| 0x00299050 | fighter_enter_airborne_0406_00299050 | alta | no | no |
| 0x00299340 | fighter_enter_airborne_00299340 | alta | no | no |
| 0x00299430 | fighter_start_airborne_reaction_00299430 | alta | no | no |
| 0x00299570 | (sin nombre) | - | si | no |
| 0x002998B0 | fighter_update_stagger_002998B0 | alta | no | no |
| 0x002999A0 | fighter_update_stagger_0308_002999A0 | alta | no | no |
| 0x00299AA0 | fighter_enter_stagger_0308_00299AA0 | alta | si | no |
| 0x00299BC0 | fighter_enter_stagger_030A_00299BC0 | alta | no | no |
| 0x00299CF0 | fighter_enter_stagger_0309_00299CF0 | alta | no | no |
| 0x00299E20 | fighter_enter_stagger_0307_00299E20 | alta | no | no |
| 0x00299F50 | fighter_enter_stagger_0306_00299F50 | alta | no | no |
| 0x0029A080 | fighter_enter_stagger_0305_0029A080 | alta | no | no |
| 0x0029A1B0 | fighter_enter_stagger_0304_0029A1B0 | alta | no | no |
| 0x0029A2E0 | fighter_enter_stagger_0303_0029A2E0 | alta | no | no |
| 0x0029A420 | fighter_enter_stagger_0302_0029A420 | alta | no | no |
| 0x0029A550 | fighter_enter_stagger_0301_0029A550 | alta | no | no |
| 0x0029A680 | fighter_enter_stagger_0300_0029A680 | alta | no | no |
| 0x0029AB00 | fighter_update_guard_break_0112_0029AB00 | alta | no | no |
| 0x0029ABC0 | fighter_enter_guard_break_0112_0029ABC0 | alta | no | no |
| 0x0029ACB0 | fighter_update_just_guard_0111_0029ACB0 | media | si | no |
| 0x0029AE20 | fighter_update_guard_hit_0110_0029AE20 | alta | si | no |
| 0x0029AFA0 | fighter_update_guard_010F_0029AFA0 | alta | no | no |
| 0x0029B1C0 | fighter_guard_impact_0029B1C0 | media | no | no |
| 0x0029B590 | fighter_enter_just_guard_0111_0029B590 | media | no | no |
| 0x0029B740 | fighter_enter_guard_010F_0029B740 | alta | no | no |
| 0x0029B870 | fighter_update_fall_010D_0029B870 | alta | no | no |
| 0x0029B970 | fighter_enter_landing_010E_0029B970 | alta | si | no |
| 0x0029BA40 | fighter_enter_fall_010D_0029BA40 | alta | si | no |
| 0x0029BAF0 | fighter_enter_run_stop_010C_0029BAF0 | alta | no | no |
| 0x0029BC30 | fighter_update_run_010B_0029BC30 | alta | si | no |
| 0x0029BF40 | fighter_enter_run_010B_0029BF40 | alta | si | no |
| 0x0029C340 | fighter_update_dash_0029C340 | alta | no | no |
| 0x0029C5E0 | fighter_enter_dash_side_down_0109_0029C5E0 | alta | si | no |
| 0x0029C820 | fighter_enter_dash_side_up_010A_0029C820 | alta | si | no |
| 0x0029CA60 | fighter_enter_dash_back_0108_0029CA60 | alta | si | no |
| 0x0029CCA0 | fighter_enter_dash_forward_0107_0029CCA0 | alta | si | no |
| 0x0029CEF0 | fighter_update_ai_walk_0113_0029CEF0 | media | no | no |
| 0x0029CFF0 | fighter_enter_ai_walk_0113_0029CFF0 | media | no | no |
| 0x0029D0A0 | fighter_update_step_0029D0A0 | alta | si | no |
| 0x0029D420 | fighter_enter_step_side_down_0105_0029D420 | alta | no | no |
| 0x0029D4D0 | fighter_enter_step_side_up_0106_0029D4D0 | alta | no | no |
| 0x0029D580 | fighter_enter_step_back_0104_0029D580 | alta | no | no |
| 0x0029D630 | fighter_enter_step_forward_0103_0029D630 | alta | no | no |
| 0x0029D6E0 | fighter_update_free_run_0102_0029D6E0 | alta | si | no |
| 0x0029D9A0 | fighter_enter_free_run_0102_0029D9A0 | alta | no | no |
| 0x0029DA40 | fighter_update_walk_0101_0029DA40 | alta | no | no |
| 0x0029DBF0 | fighter_enter_walk_0101_0029DBF0 | alta | no | no |
| 0x0029DC70 | fighter_update_idle_0100_0029DC70 | alta | no | no |
| 0x0029DE50 | fighter_enter_idle_0100_0029DE50 | alta | si | no |
| 0x0029E030 | fighter_enter_gauge_full_0005_0029E030 | alta | si | no |
| 0x0029E250 | fighter_enter_standing_defeat_0602_0029E250 | alta | si | no |
| 0x0029E310 | fighter_enter_action_0004_0029E310 | alta | no | no |
| 0x0029E440 | fighter_set_action_0029E440 | alta | no | no |
| 0x0029E7C0 | fighter_dispatch_action_0029E7C0 | alta | no | no |
| 0x0029F010 | (sin nombre) | - | si | no |
| 0x0029F140 | (sin nombre) | - | si | no |
| 0x0029F2E0 | (sin nombre) | - | si | no |
| 0x0029F410 | (sin nombre) | - | si | no |
| 0x0029FC50 | fighter_update_0029FC50 | alta | si | no |
| 0x002A0FD0 | (sin nombre) | - | si | no |
| 0x002A1130 | (sin nombre) | - | si | no |
| 0x002A1320 | (sin nombre) | - | si | no |
| 0x002A14D0 | (sin nombre) | - | si | no |
| 0x002A1750 | (sin nombre) | - | si | no |
| 0x002A18F0 | (sin nombre) | - | si | no |
| 0x002A1CD0 | (sin nombre) | - | si | no |
| 0x002A23F0 | (sin nombre) | - | si | no |
| 0x002A24B0 | fighter_update_motion_002A24B0 | media | si | no |
| 0x002A2DA0 | fighter_limit_rival_distance_002A2DA0 | media | si | no |
| 0x002A3120 | (sin nombre) | - | si | no |
| 0x002A3190 | (sin nombre) | - | si | no |
| 0x002A3200 | (sin nombre) | - | si | no |
| 0x002A36F0 | (sin nombre) | - | si | no |
| 0x002A3B70 | (sin nombre) | - | si | no |
| 0x002A40E0 | fighter_check_hits_002A40E0 | alta | no | no |
| 0x002A4200 | fighter_receive_contact_002A4200 | alta | no | no |
| 0x002A4740 | fighter_guard_contact_002A4740 | alta | no | no |
| 0x002A4F80 | fighter_take_chip_damage_002A4F80 | media | no | no |
| 0x002A51D0 | fighter_take_direct_hit_002A51D0 | media | no | no |
| 0x002A5340 | fighter_add_hp_002A5340 | alta | no | no |
| 0x002A5430 | fighter_take_hit_002A5430 | alta | si | no |
| 0x002A5AF0 | fighter_compute_damage_002A5AF0 | alta | no | no |
| 0x002A5C80 | fighter_start_hit_reaction_002A5C80 | alta | no | no |
| 0x002A61C0 | (sin nombre) | - | si | no |
| 0x002A62C0 | fighter_integrate_velocity_002A62C0 | alta | si | no |
| 0x002A6550 | (sin nombre) | - | si | no |
| 0x002A66C0 | (sin nombre) | - | si | no |
| 0x002A69A0 | (sin nombre) | - | si | no |
| 0x002A6AA0 | fighter_play_motion_002A6AA0 | alta | no | no |
| 0x002A6CA0 | (sin nombre) | - | si | no |
| 0x002A6F40 | (sin nombre) | - | si | no |
| 0x002A7080 | fighter_play_voice_002A7080 | media | si | no |
| 0x002A71D0 | fighter_play_bank2_sound_002A71D0 | media | si | no |
| 0x002A73E0 | (sin nombre) | - | si | no |
| 0x002A74B0 | fighter_play_common_sound_002A74B0 | alta | si | no |
| 0x002A77B0 | (sin nombre) | - | si | no |
| 0x002A80B0 | (sin nombre) | - | si | no |
| 0x002A8C00 | fighter_construct_002A8C00 | media | si | no |
| 0x002A9FD0 | mat4_copy_002A9FD0 | alta | si | no |
| 0x002AD070 | (sin nombre) | - | si | no |
| 0x002AD3D0 | (sin nombre) | - | si | no |
| 0x002AD810 | (sin nombre) | - | si | no |
| 0x002ADAA0 | (sin nombre) | - | si | no |
| 0x002AE320 | (sin nombre) | - | si | no |
| 0x002AE510 | (sin nombre) | - | si | no |
| 0x002AE9A0 | (sin nombre) | - | si | no |
| 0x002AECB0 | (sin nombre) | - | si | no |
| 0x002AEE90 | (sin nombre) | - | si | no |
| 0x002AF500 | (sin nombre) | - | si | no |
| 0x002AF7A0 | (sin nombre) | - | si | no |
| 0x002AFA30 | (sin nombre) | - | si | no |
| 0x002AFD80 | (sin nombre) | - | si | no |
| 0x002B0A00 | (sin nombre) | - | si | no |
| 0x002B15F0 | control_get_fighter_002B15F0 | alta | no | no |
| 0x002B3260 | player_control_free_move_002B3260 | alta | no | no |
| 0x002B3710 | defense_factor_by_cosmo_level_002B3710 | media | no | no |
| 0x002B3730 | attack_factor_by_cosmo_level_002B3730 | media | no | no |
| 0x002B3C30 | fighter_status_clear_effect_002B3C30 | alta | no | no |
| 0x002B3C50 | fighter_status_has_effect_002B3C50 | alta | no | no |
| 0x002B3CE0 | fighter_status_set_effect_002B3CE0 | alta | no | no |
| 0x002B3D40 | fighter_status_gauge_is_full_002B3D40 | alta | no | no |
| 0x002B3D70 | fighter_status_add_gauge_002B3D70 | alta | no | no |
| 0x002B3F20 | fighter_status_set_gauge_level_002B3F20 | media | no | no |
| 0x002B4220 | fighter_status_gauge_will_fill_002B4220 | media | no | no |
| 0x002B42D0 | fighter_status_add_pending_gauge_002B42D0 | alta | no | no |
| 0x002B43A0 | fighter_update_cosmo_002B43A0 | alta | no | no |
| 0x002B4520 | fighter_status_effective_cosmo_002B4520 | alta | no | no |
| 0x002B4740 | fighter_status_hp_fraction_002B4740 | alta | no | no |
| 0x002B47C0 | fighter_status_dead_time_below_limit_002B47C0 | media | no | no |
| 0x002B4810 | fighter_status_tick_dead_time_002B4810 | media | no | no |
| 0x002B4BD0 | (sin nombre) | - | si | no |
| 0x002B4CD0 | fighter_status_reset_hit_stop_002B4CD0 | media | no | no |
| 0x002B4D00 | fighter_status_reset_attack_002B4D00 | alta | si | no |
| 0x002B4DB0 | (sin nombre) | - | si | no |
| 0x002B5720 | SetLanguage | alta | si | si |
| 0x002B5730 | maybe_SetVoice | media | no | no |
| 0x002B57B0 | title_load_logo_and_caution_002B57B0 | alta | no | no |
| 0x002B6360 | logos_screen_construct_002B6360 | alta | no | no |
| 0x002B7780 | ssd_client_init_002B7780 | media | no | no |
| 0x002B85F8 | (sin nombre) | - | si | no |
| 0x002BC700 | maybe_ADXB_DecodeHeaderAdx_002BC700 | media | no | no |
| 0x002BFF68 | adxf_ChkPrmPt_002BFF68 | alta | no | no |
| 0x002C0A68 | adxf_GetPtStat_002C0A68 | alta | no | no |
| 0x002C0F40 | adxf_CreateAdxFs_002C0F40 | alta | no | no |
| 0x002C0FD8 | adxf_SetFileInfoEx_002C0FD8 | alta | no | no |
| 0x002C1810 | adxf_ReadSj32_002C1810 | alta | no | no |
| 0x002C1968 | adxf_ReadNw32_002C1968 | alta | no | no |
| 0x002C1B50 | adxf_ReadNw_002C1B50 | alta | no | no |
| 0x002C1BC8 | adxf_Stop_002C1BC8 | alta | no | no |
| 0x002C1CF0 | adxf_StopNw_002C1CF0 | alta | no | no |
| 0x002C1F60 | adxf_Seek_002C1F60 | alta | no | no |
| 0x002C20B0 | ADXF_Tell_002C20B0 | alta | no | no |
| 0x002C2190 | adxf_GetFsizeSct_002C2190 | alta | no | no |
| 0x002C2250 | adxf_GetNumReqSct_002C2250 | alta | no | no |
| 0x002C22D8 | adxf_GetNumReadSct_002C22D8 | alta | no | no |
| 0x002C2340 | adxf_GetStat_002C2340 | alta | no | no |
| 0x002C2708 | ADXF_SetReqRdSct_002C2708 | alta | no | no |
| 0x002C2FC0 | adxt_EntryFnameRange_002C2FC0 | alta | no | no |
| 0x002C3080 | adxt_EntryAfs_002C3080 | alta | no | no |
| 0x002C3178 | adxt_StartSeamless_002C3178 | alta | no | no |
| 0x002C3268 | adxt_SetSeamlessLp_002C3268 | alta | no | no |
| 0x002C3358 | adxt_StartFnameRangeLp_002C3358 | alta | no | no |
| 0x002C3548 | adxt_GetNumFiles_002C3548 | alta | no | no |
| 0x002C35B0 | adxt_ResetEntry_002C35B0 | alta | no | no |
| 0x002C36E8 | maybe_adxm_goto_svr_border_002C36E8 | media | no | no |
| 0x002CA788 | maybe_adxstmf_stat_exec_002CA788 | media | no | no |
| 0x002CB760 | adxt_Create_002CB760 | alta | no | no |
| 0x002CBBC0 | adxt_Destroy_002CBBC0 | alta | no | no |
| 0x002CC060 | adxt_StartSj_002CC060 | alta | no | no |
| 0x002CC1E8 | adxt_Stop_002CC1E8 | alta | no | no |
| 0x002CC2E0 | adxt_GetStat_002CC2E0 | alta | no | no |
| 0x002CC678 | adxt_GetTime_002CC678 | alta | no | no |
| 0x002CCA30 | adxt_GetNumSmpl_002CCA30 | alta | no | no |
| 0x002CCAB8 | adxt_GetSfreq_002CCAB8 | alta | no | no |
| 0x002CCB40 | adxt_GetNumChan_002CCB40 | alta | no | no |
| 0x002CCBC8 | adxt_GetHdrLen_002CCBC8 | alta | no | no |
| 0x002CCC50 | adxt_GetFmtBps_002CCC50 | alta | no | no |
| 0x002CCCF0 | adxt_SetOutPan_002CCCF0 | alta | no | no |
| 0x002CCE50 | adxt_GetOutPan_002CCE50 | alta | no | no |
| 0x002CCED0 | adxt_SetOutBalance_002CCED0 | alta | no | no |
| 0x002CCF90 | adxt_GetOutBalance_002CCF90 | alta | no | no |
| 0x002CD000 | adxt_SetOutVol_002CD000 | alta | no | no |
| 0x002CD0A8 | adxt_GetOutVol_002CD0A8 | alta | no | no |
| 0x002CD378 | adxt_SetSvrFreq_002CD378 | alta | no | no |
| 0x002CD410 | adxt_SetReloadTime_002CD410 | alta | no | no |
| 0x002CD4F0 | adxt_ResetReloadTime_002CD4F0 | alta | no | no |
| 0x002CD5B0 | adxt_SetReloadSct_002CD5B0 | alta | no | no |
| 0x002CD648 | adxt_GetNumSctIbuf_002CD648 | alta | no | no |
| 0x002CD6F0 | adxt_GetNumSmplObuf_002CD6F0 | alta | no | no |
| 0x002CD798 | adxt_GetIbufRemainTime_002CD798 | alta | no | no |
| 0x002CD8B8 | ADXT_IsIbufSafety_002CD8B8 | alta | no | no |
| 0x002CD9A8 | adxt_IsCompleted_002CD9A8 | alta | no | no |
| 0x002CDB70 | adxt_GetErrCode_002CDB70 | alta | no | no |
| 0x002CDBD0 | adxt_ClearErrCode_002CDBD0 | alta | no | no |
| 0x002CDC48 | adxt_GetLpCnt_002CDC48 | alta | no | no |
| 0x002CDCB8 | adxt_SetLpFlg_002CDCB8 | alta | no | no |
| 0x002CDD20 | adxt_GetInputSj_002CDD20 | alta | no | no |
| 0x002CDD90 | adxt_SetWaitPlayStart_002CDD90 | alta | no | no |
| 0x002CDDF8 | adxt_IsReadyPlayStart_002CDDF8 | alta | no | no |
| 0x002CDE68 | adxt_Pause_002CDE68 | alta | no | no |
| 0x002CDFD0 | adxt_GetStatPause_002CDFD0 | alta | no | no |
| 0x002CE4E8 | adxt_GetDecNumSmpl_002CE4E8 | alta | no | no |
| 0x002CE558 | adxt_GetDecDtLen_002CE558 | alta | no | no |
| 0x002CE5E0 | ADXT_SetCbDec_002CE5E0 | alta | no | no |
| 0x002CE9E0 | adxt_SetKeyString_002CE9E0 | alta | no | no |
| 0x002CEB40 | adxt_StartAfs_002CEB40 | alta | no | no |
| 0x002CEC98 | adxt_StartFnameRange_002CEC98 | alta | no | no |
| 0x002CF1B0 | maybe_adxt_trap_entry_002CF1B0 | media | no | no |
| 0x002CF728 | maybe_adxt_stat_decinfo_002CF728 | media | no | no |
| 0x002D0418 | adxt_ExecHndl_002D0418 | alta | no | no |
| 0x002D0E68 | cvFsAddDev_002D0E68 | alta | no | no |
| 0x002D10C8 | cvFsDelDev_002D10C8 | alta | no | no |
| 0x002D11A0 | cvFsSetDefDev_002D11A0 | alta | no | no |
| 0x002D13A0 | cvFsOpen_002D13A0 | alta | no | no |
| 0x002D16F0 | cvFsClose_002D16F0 | alta | no | no |
| 0x002D1768 | cvFsTell_002D1768 | alta | no | no |
| 0x002D17D0 | cvFsSeek_002D17D0 | alta | no | no |
| 0x002D1838 | cvFsReqRd_002D1838 | alta | no | no |
| 0x002D18A0 | cvFsReqWr_002D18A0 | alta | no | no |
| 0x002D1908 | cvFsStopTr_002D1908 | alta | no | no |
| 0x002D19C0 | cvFsGetStat_002D19C0 | alta | no | no |
| 0x002D1A28 | cvFsGetFileSize_002D1A28 | alta | no | no |
| 0x002D1AE8 | cvFsGetFileSizeEx_002D1AE8 | alta | no | no |
| 0x002D1BB8 | cvFsGetFileSizeByHndl_002D1BB8 | alta | no | no |
| 0x002D1C18 | cvFsGetFreeSize_002D1C18 | alta | no | no |
| 0x002D1D58 | cvFsGetSctLen_002D1D58 | alta | no | no |
| 0x002D1DC0 | cvFsSetSctLen_002D1DC0 | alta | no | no |
| 0x002D1E18 | cvFsGetNumTr_002D1E18 | alta | no | no |
| 0x002D1E80 | cvFsChangeDir_002D1E80 | alta | no | no |
| 0x002D21D0 | cvFsGetMaxByteRate_002D21D0 | alta | no | no |
| 0x002D2228 | cvFsMakeDir_002D2228 | alta | no | no |
| 0x002D22E8 | cvFsRemoveDir_002D22E8 | alta | no | no |
| 0x002D23A8 | cvFsDeleteFile_002D23A8 | alta | no | no |
| 0x002D2468 | cvFsGetDevName_002D2468 | alta | no | no |
| 0x002D2518 | cvFsOptFn1_002D2518 | alta | no | no |
| 0x002D2580 | cvFsOptFn2_002D2580 | alta | no | no |
| 0x002D25E8 | cvFsSetCurVolume_002D25E8 | alta | no | no |
| 0x002D26B0 | cvFsAddVolumeEx_002D26B0 | alta | no | no |
| 0x002D27B8 | cvFsDelVolume_002D27B8 | alta | no | no |
| 0x002D2878 | cvFsGetVolumeInfo_002D2878 | alta | no | no |
| 0x002D2948 | cvFsSetDefVol_002D2948 | alta | no | no |
| 0x002D2B10 | cvFsGetNumTr64_002D2B10 | alta | no | no |
| 0x002D2D20 | cvFsGetFsys64Info_002D2D20 | alta | no | no |
| 0x002D5428 | dvCiGetFileSize_002D5428 | alta | no | no |
| 0x002D5540 | dvCiOpen_002D5540 | alta | no | no |
| 0x002D57E0 | dvCiReqRd_002D57E0 | alta | no | no |
| 0x002D5988 | maybe_dvCiStopTr_002D5988 | media | no | no |
| 0x002D6650 | dvCiLoadDirInfo_002D6650 | alta | no | no |
| 0x002D6E80 | htCiGetFileSize_002D6E80 | alta | no | no |
| 0x002D7400 | htCiReqRd_002D7400 | alta | no | no |
| 0x002D7590 | maybe_htCiStopTr_002D7590 | media | no | no |
| 0x002D82A8 | htCiLoadDirInfo_002D82A8 | alta | no | no |
| 0x002D9570 | mfci_get_adr_size_002D9570 | alta | no | no |
| 0x002D97E8 | mfCiOpen_002D97E8 | alta | no | no |
| 0x002D99C8 | mfCiReqRd_002D99C8 | alta | no | no |
| 0x002D9CC8 | mfCiOpenEntry_002D9CC8 | alta | no | no |
| 0x002DA9D8 | maybe_PS2RNA_SetupVoice_002DA9D8 | media | no | no |
| 0x002DB2C0 | maybe_PS2RNA_Init_002DB2C0 | media | no | no |
| 0x002DBAA8 | maybe_PS2RNA_Start_002DBAA8 | media | no | no |
| 0x002DC990 | maybe_PS2RNA_SetStmHdInfo_002DC990 | media | no | no |
| 0x002DFC38 | maybe_svm_unlock_002DFC38 | media | no | no |
| 0x002E05C8 | maybe_SVM_ExecSvrFuncId_002E05C8 | media | no | no |
| 0x002EF498 | maybe_MwsfdCrePrm_002EF498 | media | no | no |
| 0x002EF620 | mwPlyCalcWorkCprmSfd_002EF620 | alta | no | no |
| 0x002EF6D0 | maybe_MWSFCRE_SetSupplySj_002EF6D0 | media | no | no |
| 0x002F0198 | maybe_mwsfcre_AttachPicUsrBuf_002F0198 | media | no | no |
| 0x002F02F8 | maybe_MWSFCRE_DestroySfd_002F02F8 | media | no | no |
| 0x002F0490 | maybe_MWSFCRE_ResetSfdHn_002F0490 | media | no | no |
| 0x002F0BD0 | maybe_mwPlyGetHdrInf_002F0BD0 | media | no | no |
| 0x002F0EA8 | maybe_MWSFD_Malloc_002F0EA8 | media | no | no |
| 0x002F10D0 | mwPlySetFrmSync_002F10D0 | alta | no | no |
| 0x002F1128 | mwPlyGetFrmSync_002F1128 | alta | no | no |
| 0x002F1180 | mwPlyGetCurFrm_002F1180 | alta | no | no |
| 0x002F1680 | maybe_mwl_convPtypeFromSFD_002F1680 | media | no | no |
| 0x002F16E8 | maybe_mwsffrm_DecideFrmType_002F16E8 | media | no | no |
| 0x002F1A40 | maybe_mwl_convPtypeToSFD_002F1A40 | media | no | no |
| 0x002F1AD8 | mwPlyRelCurFrm_002F1AD8 | alta | no | no |
| 0x002F1B80 | mwPlyIsNextFrmReady_002F1B80 | alta | no | no |
| 0x002F1CA8 | mwPlyGetNumSkipDisp_002F1CA8 | alta | no | no |
| 0x002F2360 | mwPlyGetNumRemainFrm_002F2360 | alta | no | no |
| 0x002F23F8 | mwPlyInitSfdFx_002F23F8 | alta | no | no |
| 0x002F28E8 | maybe_mwPlySfdInit_002F28E8 | media | no | no |
| 0x002F2CF8 | maybe_mwPlySfdStandby_002F2CF8 | media | no | no |
| 0x002F2D38 | maybe_mwPlySfdStart_002F2D38 | media | no | no |
| 0x002F2E68 | maybe_mw_sfd_start_ex_002F2E68 | media | no | no |
| 0x002F2F70 | mwPlyStartFname_002F2F70 | alta | no | no |
| 0x002F3078 | mwSfdStartMem_002F3078 | alta | no | no |
| 0x002F3128 | mwSfdStartSj_002F3128 | alta | no | no |
| 0x002F32A8 | mwSfdPause_002F32A8 | alta | no | no |
| 0x002F33C8 | mwPlyStartAfs_002F33C8 | alta | no | no |
| 0x002F36D0 | mwPlyStartFnameRange_002F36D0 | alta | no | no |
| 0x002F3CC8 | mwPlySetAudioSw_002F3CC8 | alta | no | no |
| 0x002F3D48 | mwPlyGetSfdHn_002F3D48 | alta | no | no |
| 0x002F3D88 | mwPlyGetAdxtHn_002F3D88 | alta | no | no |
| 0x002F3DD8 | mwPlyGetNumDropFrm_002F3DD8 | alta | no | no |
| 0x002F3E40 | mwPlyGetNumSkipDec_002F3E40 | alta | no | no |
| 0x002F3FE0 | mwPlyGetNumAudioCh_002F3FE0 | alta | no | no |
| 0x002F4038 | mwPlySetVideoCh_002F4038 | alta | no | no |
| 0x002F40D0 | mwPlyGetNumVideoCh_002F40D0 | alta | no | no |
| 0x002F4290 | mwPlySetLimitTime_002F4290 | alta | no | no |
| 0x002F4300 | mwSfdGetStat_002F4300 | alta | no | no |
| 0x002F43E0 | mwPlySetSyncMode_002F43E0 | alta | no | no |
| 0x002F4538 | mwPlyGetSyncMode_002F4538 | alta | no | no |
| 0x002F45D8 | mwPlyGetNumDecPool_002F45D8 | alta | no | no |
| 0x002F4640 | mwPlyGetNumTotalDec_002F4640 | alta | no | no |
| 0x002F46C8 | mwSfdGetTime_002F46C8 | alta | no | no |
| 0x002F47D0 | mwSfdSetOutVol_002F47D0 | alta | no | no |
| 0x002F4840 | mwSfdGetOutVol_002F4840 | alta | no | no |
| 0x002F48B8 | mwSfdSetOutPan_002F48B8 | alta | no | no |
| 0x002F4928 | mwSfdGetOutPan_002F4928 | alta | no | no |
| 0x002F4A88 | mwPlyGetNumSkipEmptyB_002F4A88 | alta | no | no |
| 0x002F4AE0 | mwPlySetEmptyBpicSkip_002F4AE0 | alta | no | no |
| 0x002F4B50 | mwPlyGetInputSj_002F4B50 | alta | no | no |
| 0x002F4B90 | mwPlyGetPlyInf_002F4B90 | alta | no | no |
| 0x002F4C28 | mwPlyGetFlowInf_002F4C28 | alta | no | no |
| 0x002F55A8 | mwPlyFxCnvFrmZ16_002F55A8 | alta | no | no |
| 0x002F5650 | mwPlyFxCnvFrmZ32_002F5650 | alta | no | no |
| 0x002F56F8 | mwPlyFxSetCompoMode_002F56F8 | alta | no | no |
| 0x002F5918 | mwPlyFxGetOutBufPitchHeight_002F5918 | alta | no | no |
| 0x002F59C8 | MWSFSFX_SetOutBufSize_002F59C8 | alta | no | no |
| 0x002F5F58 | maybe_mwPlyAttachAddInfBuf_002F5F58 | media | no | no |
| 0x002F63D0 | MWSFD_MakeTblZ32_002F63D0 | alta | no | no |
| 0x002F6860 | mwPlyEntryFname_002F6860 | alta | no | no |
| 0x002F6920 | mwPlyStartSeamless_002F6920 | alta | no | no |
| 0x002F69B0 | mwPlySetLpFlg_002F69B0 | alta | no | no |
| 0x002F6A08 | mwPlyStartFnameLp_002F6A08 | alta | no | no |
| 0x002F6AB0 | mwPlyReleaseLp_002F6AB0 | alta | no | no |
| 0x002F6B08 | mwPlyReleaseSeamless_002F6B08 | alta | no | no |
| 0x002F6B68 | mwPlyEntryAfs_002F6B68 | alta | no | no |
| 0x002F6C28 | mwPlyStartAfsLp_002F6C28 | alta | no | no |
| 0x002F6CB0 | mwPlyEntryFnameRange_002F6CB0 | alta | no | no |
| 0x002F6D38 | mwPlyStartFnameRangeLp_002F6D38 | alta | no | no |
| 0x002F6DD8 | mwPlyGetSlFname_002F6DD8 | alta | no | no |
| 0x002F6F80 | mwPlyLinkStm_002F6F80 | alta | no | no |
| 0x002F7688 | MWSST_Create_002F7688 | alta | no | no |
| 0x002F80B8 | maybe_MWSTM_ReqStart_002F80B8 | media | no | no |
| 0x002F8178 | maybe_mwlSfdExecDecSvrPlaying_002F8178 | media | no | no |
| 0x002F86E0 | maybe_mwPlyExecSvrHndl_002F86E0 | media | no | no |
| 0x002F88E0 | MWSFSVR_IsSvrBdrHndl_002F88E0 | alta | no | no |
| 0x003136F0 | maybe_Vif1ChannelReset | baja | no | no |
| 0x00315040 | maybe_StartStream | media | si | no |
| 0x00315100 | maybe_CreateStreamManager | media | si | si |
| 0x00315190 | maybe_DestroyStreamManager | media | si | no |
| 0x00315240 | maybe_ConstructStreamManager | media | si | si |
| 0x00315300 | maybe_CallEachElement | media | si | no |
| 0x00315540 | maybe_DestroyElementList | media | si | no |
| 0x003155C0 | maybe_ConstructElementList | media | si | no |
| 0x00315610 | maybe_DrawIfPresent | media | si | no |
| 0x00315650 | (sin nombre) | - | si | no |
| 0x00315820 | maybe_IsStreamIdle | media | si | no |
| 0x00315890 | maybe_HasNoPendingRequests | media | si | no |
| 0x003158A0 | maybe_QueueStreamRequest | media | si | no |
| 0x00315AC0 | maybe_SetStreamPause | media | si | no |
| 0x00315DD0 | maybe_OpenStream | media | si | no |
| 0x00315E70 | maybe_GetStreamBufferSize | media | si | no |
| 0x00315E80 | maybe_DestroyStream | media | si | no |
| 0x00315F20 | maybe_ConstructStream | media | si | no |
| 0x00315FF0 | maybe_DestroyCursorObject | media | si | no |
| 0x00316040 | maybe_ConstructCursorObject | media | si | no |
| 0x00316380 | (sin nombre) | - | si | no |
| 0x00316460 | (sin nombre) | - | si | no |
| 0x00316540 | (sin nombre) | - | si | no |
| 0x00316640 | (sin nombre) | - | si | no |
| 0x003166C0 | (sin nombre) | - | si | no |
| 0x003167C0 | (sin nombre) | - | si | no |
| 0x00316A50 | (sin nombre) | - | si | no |
| 0x00316AF0 | (sin nombre) | - | si | no |
| 0x003179A0 | (sin nombre) | - | si | no |
| 0x00317A00 | (sin nombre) | - | si | no |
| 0x00317BC0 | (sin nombre) | - | si | no |
| 0x00317E20 | (sin nombre) | - | si | no |
| 0x00317F70 | (sin nombre) | - | si | no |
| 0x00318450 | (sin nombre) | - | si | no |
| 0x003185A0 | (sin nombre) | - | si | no |
| 0x00318610 | (sin nombre) | - | si | no |
| 0x00318680 | (sin nombre) | - | si | no |
| 0x003188A0 | (sin nombre) | - | si | no |
| 0x00318DC0 | (sin nombre) | - | si | no |
| 0x00318F30 | (sin nombre) | - | si | no |
| 0x0031A050 | (sin nombre) | - | si | no |
| 0x0031A3D0 | camera_build_view_0031A3D0 | alta | si | no |
| 0x0031A480 | (sin nombre) | - | si | no |
| 0x0031B100 | (sin nombre) | - | si | no |
| 0x0031C2F0 | (sin nombre) | - | si | no |
| 0x0031C370 | (sin nombre) | - | si | no |
| 0x0031C430 | (sin nombre) | - | si | no |
| 0x0031C930 | (sin nombre) | - | si | no |
| 0x0031D0A0 | (sin nombre) | - | si | no |
| 0x0031D280 | (sin nombre) | - | si | no |
| 0x0031D6A0 | (sin nombre) | - | si | no |
| 0x0031D830 | (sin nombre) | - | si | no |
| 0x0031D8D0 | (sin nombre) | - | si | no |
| 0x0031DD10 | (sin nombre) | - | si | no |
| 0x0031DEB0 | (sin nombre) | - | si | no |
| 0x0031E1C0 | (sin nombre) | - | si | no |
| 0x0031E310 | (sin nombre) | - | si | no |
| 0x0031E480 | (sin nombre) | - | si | no |
| 0x0031E630 | (sin nombre) | - | si | no |
| 0x0031E840 | frame_swap_if_paths_idle_0031E840 | media | si | no |
| 0x0031E9A0 | (sin nombre) | - | si | no |
| 0x0031EBF0 | Thunk_to_0031E630 | alta | no | no |
| 0x0031F1B0 | (sin nombre) | - | si | no |
| 0x0031F240 | (sin nombre) | - | si | no |
| 0x0031F260 | (sin nombre) | - | si | no |
| 0x0031F7F0 | frame_clear_gs_signal_and_finish_0031F7F0 | media | si | no |
| 0x003225F0 | (sin nombre) | - | si | no |
| 0x003226E0 | (sin nombre) | - | si | no |
| 0x00322740 | mat4_multiply_00322740 | alta | si | no |
| 0x00322810 | (sin nombre) | - | si | no |
| 0x003229D0 | (sin nombre) | - | si | no |
| 0x00322B90 | rotation_matrix_about_z_00322B90 | alta | no | no |
| 0x00322BF0 | rotation_matrix_about_y_00322BF0 | alta | no | no |
| 0x00322C50 | rotation_matrix_about_x_00322C50 | alta | no | no |
| 0x00322CE0 | mat4_set_identity_00322CE0 | alta | si | no |
| 0x003232C0 | (sin nombre) | - | si | no |
| 0x00323440 | (sin nombre) | - | si | no |
| 0x00323550 | (sin nombre) | - | si | no |
| 0x00323630 | (sin nombre) | - | si | no |
| 0x00323890 | (sin nombre) | - | si | no |
| 0x00323900 | vec4_scale_copy_00323900 | alta | si | no |
| 0x00323970 | vec4_add_copy_00323970 | alta | si | no |
| 0x003239D0 | (sin nombre) | - | si | no |
| 0x00323A50 | (sin nombre) | - | si | no |
| 0x00323AC0 | vec4_scale_inplace_00323AC0 | alta | si | no |
| 0x00323B10 | vec4_scale_00323B10 | alta | si | no |
| 0x00323B80 | vec4_subtract_00323B80 | alta | si | no |
| 0x00323BE0 | vec4_add_in_place_00323BE0 | alta | si | no |
| 0x00323C30 | vec4_add_00323C30 | alta | si | no |
| 0x00323C90 | vec4_mul_components_00323C90 | alta | si | no |
| 0x00323CF0 | vec3_cross_00323CF0 | alta | si | no |
| 0x00323D60 | vec4_dot_00323D60 | alta | si | no |
| 0x00323DD0 | vec3_dot_00323DD0 | alta | si | no |
| 0x00323E30 | vec3_length_00323E30 | alta | si | no |
| 0x00323E90 | (sin nombre) | - | si | no |
| 0x00323F00 | vec3_normalize_00323F00 | alta | si | no |
| 0x00324110 | owned_string_construct_00324110 | media | no | no |
| 0x003246D0 | (sin nombre) | - | si | no |
| 0x00324790 | (sin nombre) | - | si | no |
| 0x00324A80 | display_swap_buffers_00324A80 | alta | si | no |
| 0x00324BD0 | display_construct_00324BD0 | alta | si | no |
| 0x003250B0 | display_clear_vram_003250B0 | alta | si | no |
| 0x003253A0 | (sin nombre) | - | si | no |
| 0x00325430 | (sin nombre) | - | si | no |
| 0x00325650 | (sin nombre) | - | si | no |
| 0x003256D0 | (sin nombre) | - | si | no |
| 0x00325720 | (sin nombre) | - | si | no |
| 0x003276D0 | (sin nombre) | - | si | no |
| 0x00327810 | (sin nombre) | - | si | no |
| 0x00327980 | (sin nombre) | - | si | no |
| 0x00327B00 | (sin nombre) | - | si | no |
| 0x00327B90 | (sin nombre) | - | si | no |
| 0x00327D50 | (sin nombre) | - | si | no |
| 0x00327EB0 | (sin nombre) | - | si | no |
| 0x00327F40 | (sin nombre) | - | si | no |
| 0x00328070 | (sin nombre) | - | si | no |
| 0x00328460 | (sin nombre) | - | si | no |
| 0x00328650 | (sin nombre) | - | si | no |
| 0x00328B60 | (sin nombre) | - | si | no |
| 0x00328BD0 | (sin nombre) | - | si | no |
| 0x00328E60 | (sin nombre) | - | si | no |
| 0x00329B50 | (sin nombre) | - | si | no |
| 0x00329CA0 | (sin nombre) | - | si | no |
| 0x0032CD68 | (sin nombre) | - | si | no |
| 0x0032E370 | (sin nombre) | - | si | no |
| 0x0032E6C0 | (sin nombre) | - | si | no |
| 0x0032EA20 | (sin nombre) | - | si | no |
| 0x0032F300 | (sin nombre) | - | si | no |
| 0x0032FE80 | (sin nombre) | - | si | no |
| 0x00330C20 | (sin nombre) | - | si | no |
| 0x00330FB0 | (sin nombre) | - | si | no |
| 0x00330FE0 | (sin nombre) | - | si | no |
| 0x00332530 | event_script_run_00332530 | media | si | no |
| 0x00333520 | (sin nombre) | - | si | no |
| 0x00333E70 | palace_run_update_00333E70 | alta | no | no |
| 0x00334410 | palace_run_construct_00334410 | alta | no | no |
| 0x00334C60 | (sin nombre) | - | si | no |
| 0x003352E0 | continue_screen_open_003352E0 | media | no | no |
| 0x00335480 | continue_screen_construct_00335480 | media | no | no |
| 0x00337400 | (sin nombre) | - | si | no |
| 0x00337B40 | (sin nombre) | - | si | no |
| 0x00337C60 | (sin nombre) | - | si | no |
| 0x00338890 | (sin nombre) | - | si | no |
| 0x00338D60 | (sin nombre) | - | si | no |
| 0x00339240 | (sin nombre) | - | si | no |
| 0x0033A5E0 | ai_control_decide_0033A5E0 | media | no | no |
| 0x0033A6E0 | ai_control_load_parameters_0033A6E0 | alta | no | no |
| 0x0033AE50 | ai_control_try_big_bang_attack_0033AE50 | alta | no | no |
| 0x0033B190 | ai_control_try_revive_0033B190 | alta | no | no |
| 0x0033B530 | ai_control_try_cosmo_0033B530 | alta | no | no |
| 0x0033B880 | ai_control_try_special_0033B880 | alta | no | no |
| 0x0033BD80 | ai_control_throw_attack_0033BD80 | media | no | no |
| 0x0033BE90 | ai_control_pick_attack_0033BE90 | media | no | no |
| 0x0033C4D0 | ai_control_try_attack_0033C4D0 | alta | no | no |
| 0x0033CFA0 | ai_control_try_guard_0033CFA0 | alta | no | no |
| 0x0033D720 | ai_control_try_dash_0033D720 | alta | no | no |
| 0x0033D8B0 | ai_control_return_to_idle_0033D8B0 | alta | no | no |
| 0x0033DA80 | ai_control_try_sidestep_0033DA80 | media | no | no |
| 0x0033E630 | ai_control_try_walk_0033E630 | alta | si | no |
| 0x0033E760 | ai_control_try_charge_cosmo_0033E760 | media | no | no |
| 0x0033E9D0 | ai_control_distance_to_0033E9D0 | alta | si | no |
| 0x0033EA50 | (sin nombre) | - | si | no |
| 0x0033EB70 | ai_control_update_0033EB70 | alta | no | no |
| 0x0033FFA0 | (sin nombre) | - | si | no |
| 0x00340430 | (sin nombre) | - | si | no |
| 0x00340570 | (sin nombre) | - | si | no |
| 0x00340C50 | (sin nombre) | - | si | no |
| 0x00340E80 | (sin nombre) | - | si | no |
| 0x003411C0 | (sin nombre) | - | si | no |
| 0x00341C20 | (sin nombre) | - | si | no |
| 0x00341E30 | (sin nombre) | - | si | no |
| 0x00342210 | (sin nombre) | - | si | no |
| 0x00342360 | (sin nombre) | - | si | no |
| 0x00342410 | (sin nombre) | - | si | no |
| 0x00343170 | (sin nombre) | - | si | no |
| 0x003431E0 | (sin nombre) | - | si | no |
| 0x00343250 | (sin nombre) | - | si | no |
| 0x003432C0 | (sin nombre) | - | si | no |
| 0x003433B0 | maybe_FlareDraw | media | no | no |
| 0x00344370 | Thunk_to_003433B0 | alta | no | no |
| 0x003448A0 | (sin nombre) | - | si | no |
| 0x00344B60 | (sin nombre) | - | si | no |
| 0x00345430 | (sin nombre) | - | si | no |
| 0x00345640 | (sin nombre) | - | si | no |
| 0x00345FB0 | (sin nombre) | - | si | no |
| 0x003463D0 | (sin nombre) | - | si | no |
| 0x00346760 | (sin nombre) | - | si | no |
| 0x00346B90 | (sin nombre) | - | si | no |
| 0x00346D20 | (sin nombre) | - | si | no |
| 0x00347300 | (sin nombre) | - | si | no |
| 0x00347E00 | (sin nombre) | - | si | no |
| 0x00348220 | (sin nombre) | - | si | no |
| 0x003484C0 | (sin nombre) | - | si | no |
| 0x003488E0 | (sin nombre) | - | si | no |
| 0x00348B90 | (sin nombre) | - | si | no |
| 0x00348BE0 | (sin nombre) | - | si | no |
| 0x00348D10 | (sin nombre) | - | si | no |
| 0x003495F0 | (sin nombre) | - | si | no |
| 0x003497C0 | (sin nombre) | - | si | no |
| 0x00349DF0 | (sin nombre) | - | si | no |
| 0x0034A500 | (sin nombre) | - | si | no |
| 0x0034A890 | (sin nombre) | - | si | no |
| 0x0034ACE0 | (sin nombre) | - | si | no |
| 0x0034BC20 | (sin nombre) | - | si | no |
| 0x0034C310 | story_mode_update_0034C310 | alta | no | no |
| 0x0034C5B0 | story_credits_0034C5B0 | media | no | no |
| 0x0034C7F0 | story_map_close_0034C7F0 | media | no | no |
| 0x0034CF60 | story_map_update_0034CF60 | alta | no | no |
| 0x0034E280 | story_battle_result_0034E280 | media | no | no |
| 0x0034E5D0 | story_after_battle_scene_0034E5D0 | media | no | no |
| 0x0034E7C0 | story_battle_run_0034E7C0 | alta | no | no |
| 0x0034F250 | story_battle_scene_load_0034F250 | media | no | no |
| 0x0034F710 | story_chapter_unlocks_0034F710 | media | no | no |
| 0x0034FBD0 | story_palace_run_0034FBD0 | alta | no | no |
| 0x00350030 | story_map_enter_00350030 | media | no | no |
| 0x00350530 | story_map_fade_out_00350530 | media | no | no |
| 0x00350890 | story_map_create_text_window_00350890 | media | si | no |
| 0x00350B50 | story_map_create_menu_00350B50 | media | no | no |
| 0x003514A0 | story_map_free_003514A0 | media | no | no |
| 0x00351870 | story_mode_reset_00351870 | alta | no | no |
| 0x003519A0 | story_mode_construct_003519A0 | alta | no | no |
| 0x003526C0 | video_mode_screen_height_003526C0 | alta | no | no |
| 0x00352790 | video_mode_frames_per_second_00352790 | alta | no | no |
| 0x003527D0 | video_mode_select_003527D0 | alta | no | no |
| 0x00352A00 | demo_fight_start_00352A00 | alta | no | no |
| 0x00352DB0 | demo_fight_update_00352DB0 | alta | no | no |
| 0x00352E70 | demo_fight_construct_00352E70 | alta | no | no |
| 0x00353080 | maybe_EmptyMethod2 | media | si | no |
| 0x00353090 | maybe_CreateChildInHeap5 | media | si | no |
| 0x003530E0 | maybe_ConstructGlowTask | media | si | no |
| 0x00353170 | maybe_DestroyGlowTask | media | si | no |
| 0x00353270 | maybe_AnimateGlow | media | si | si |
| 0x00353300 | maybe_ShowHighlight | media | si | si |
| 0x00353460 | maybe_Nothing | media | si | si |
| 0x00353470 | maybe_CreateInHeap | media | si | si |
| 0x003534C0 | maybe_ConstructTask | media | si | si |
| 0x00353550 | maybe_FinishIfDone | media | si | si |
| 0x003535B0 | maybe_WaitThenState4 | media | si | si |
| 0x00353640 | maybe_GetChild | media | si | si |
| 0x00353650 | maybe_UpdateByState | media | si | si |
| 0x00353720 | maybe_QueryChild | media | si | no |
| 0x00353760 | maybe_SetState3 | media | si | si |
| 0x00353770 | maybe_StartState1 | media | si | si |
| 0x003537A0 | maybe_ReleaseChildren | media | si | si |
| 0x00353840 | maybe_BuildChildScreen | media | si | no |
| 0x003539C0 | demo_story_destroy_003539C0 | alta | si | no |
| 0x00353AD0 | maybe_UpdateTwoTaskScreen | media | si | no |
| 0x00353D90 | demo_story_reset_00353D90 | alta | si | no |
| 0x00353DA0 | demo_story_construct_00353DA0 | alta | si | no |
| 0x00353E70 | maybe_LanguageScreenUpdate | media | si | si |
| 0x00354530 | maybe_BobSelectedCell | media | si | no |
| 0x00354740 | maybe_MoveColumn | media | si | no |
| 0x00354C10 | maybe_ArrangeColumns | media | si | no |
| 0x00355240 | maybe_BobSelectedRow | media | si | no |
| 0x003553A0 | maybe_MoveRow | media | si | si |
| 0x00355780 | maybe_LanguageScreenLayout | media | si | si |
| 0x00355C80 | maybe_LanguageScreenBuild | media | si | si |
| 0x00356340 | maybe_ReleaseLanguageAssets | media | si | si |
| 0x00356450 | maybe_DestroyMenu | media | si | si |
| 0x003564D0 | maybe_ConstructMenu | media | si | si |
| 0x003565F0 | maybe_DrawMenu | media | si | no |
| 0x00356770 | maybe_ReleaseMenuMembers | media | si | no |
| 0x00356880 | maybe_CreateMenuResources | media | si | no |
| 0x00356B40 | maybe_AdvanceChildMenu | media | si | no |
| 0x00356CC0 | maybe_CloseChildMenu | media | si | no |
| 0x00356E20 | maybe_ChildFlagOrOne | media | si | no |
| 0x00356E40 | maybe_AttachNewNode | media | si | no |
| 0x00356F10 | maybe_OpenChildMenu | media | si | no |
| 0x003572C0 | maybe_DiscardChildMenu | media | si | no |
| 0x00357330 | maybe_MarkChildMenu | media | si | no |
| 0x003577C0 | maybe_ForwardToMember_3577C0 | media | si | no |
| 0x003577F0 | maybe_ForwardToMember_3577F0 | media | si | no |
| 0x00357820 | maybe_ForwardToMember_357820 | media | si | no |
| 0x00357850 | maybe_ForwardToMember_357850 | media | si | no |
| 0x00357880 | maybe_ForwardToMember_357880 | media | si | no |
| 0x003578B0 | maybe_DestroyNode_3578B0 | media | si | no |
| 0x00357920 | maybe_DestroyNode_357920 | media | si | no |
| 0x00357990 | maybe_DestroyNode_357990 | media | si | no |
| 0x00357A00 | maybe_DestroyNode_357A00 | media | si | no |
| 0x00357A70 | maybe_DestroyNode_357A70 | media | si | no |
| 0x00357DB0 | maybe_ReleaseHeldObject | media | si | no |
| 0x00357DF0 | opening_movie_reset_00357DF0 | alta | si | no |
| 0x00357E00 | opening_movie_construct_00357E00 | alta | si | no |
| 0x00357EC0 | options_load_files_00357EC0 | alta | no | no |
| 0x00358950 | (sin nombre) | - | si | no |
| 0x00359100 | options_screen_construct_00359100 | alta | no | no |
| 0x00359490 | (sin nombre) | - | si | no |
| 0x003597A0 | (sin nombre) | - | si | no |
| 0x0035A250 | (sin nombre) | - | si | no |
| 0x0035A6B0 | (sin nombre) | - | si | no |
| 0x0035BFB0 | (sin nombre) | - | si | no |
| 0x0035C9B0 | (sin nombre) | - | si | no |
| 0x0035CB80 | (sin nombre) | - | si | no |
| 0x0035D440 | (sin nombre) | - | si | no |
| 0x0035D870 | (sin nombre) | - | si | no |
| 0x0035E9B0 | (sin nombre) | - | si | no |
| 0x0035EF20 | (sin nombre) | - | si | no |
| 0x0035F6F0 | (sin nombre) | - | si | no |
| 0x00361910 | (sin nombre) | - | si | no |
| 0x00363520 | (sin nombre) | - | si | no |
| 0x00363870 | (sin nombre) | - | si | no |
| 0x00363E30 | (sin nombre) | - | si | no |
| 0x00364F40 | (sin nombre) | - | si | no |
| 0x00365BE0 | (sin nombre) | - | si | no |
| 0x00366730 | (sin nombre) | - | si | no |
| 0x00367670 | result_load_files_00367670 | alta | no | no |
| 0x0036B020 | (sin nombre) | - | si | no |
| 0x0036F350 | (sin nombre) | - | si | no |
| 0x0036F3F0 | (sin nombre) | - | si | no |
| 0x0036F750 | (sin nombre) | - | si | no |
| 0x0036F7B0 | (sin nombre) | - | si | no |
| 0x0036F7F0 | (sin nombre) | - | si | no |
| 0x0036F8C0 | (sin nombre) | - | si | no |
| 0x0036FA60 | (sin nombre) | - | si | no |
| 0x0036FDD0 | tutorial_step_12_close_0036FDD0 | media | no | no |
| 0x00370070 | tutorial_lesson_11_00370070 | alta | no | no |
| 0x00370C20 | tutorial_lesson_10_00370C20 | alta | no | no |
| 0x003717E0 | tutorial_lesson_09_003717E0 | alta | no | no |
| 0x00372310 | tutorial_lesson_08_00372310 | alta | no | no |
| 0x00372E30 | tutorial_lesson_07_00372E30 | alta | no | no |
| 0x00373950 | tutorial_lesson_06_00373950 | alta | no | no |
| 0x00374630 | tutorial_lesson_05_00374630 | alta | no | no |
| 0x003750F0 | tutorial_step_04_skipped_003750F0 | media | no | no |
| 0x003752B0 | tutorial_step_03_explain_003752B0 | media | no | no |
| 0x00375470 | tutorial_step_01_ask_to_watch_00375470 | alta | no | no |
| 0x00375910 | tutorial_step_02_intro_00375910 | media | no | no |
| 0x003759E0 | tutorial_update_003759E0 | alta | no | no |
| 0x00375E80 | (sin nombre) | - | si | no |
| 0x00376670 | tutorial_start_match_00376670 | media | si | no |
| 0x00376CE0 | tutorial_construct_00376CE0 | alta | no | no |
| 0x003773F0 | (sin nombre) | - | si | no |
| 0x00377870 | (sin nombre) | - | si | no |
| 0x00377CC0 | (sin nombre) | - | si | no |
| 0x003796D0 | demon_fist_construct_003796D0 | alta | no | no |
| 0x0037A0B0 | pope_mode_update_0037A0B0 | media | si | no |
| 0x0037AE60 | pope_mode_load_files_0037AE60 | alta | no | no |
| 0x0037B860 | (sin nombre) | - | si | no |
| 0x0037BE30 | (sin nombre) | - | si | no |
| 0x0037BE70 | (sin nombre) | - | si | no |
| 0x0037C2B0 | (sin nombre) | - | si | no |
| 0x0037CC70 | zodiac_holiday_construct_0037CC70 | alta | no | no |
| 0x00382AB0 | (sin nombre) | - | si | no |
| 0x00382BC0 | (sin nombre) | - | si | no |
| 0x00385030 | holiday_new_item_load_00385030 | alta | no | no |
| 0x00386540 | holiday_load_files_00386540 | alta | no | no |
| 0x003870B0 | holiday_load_textures_003870B0 | alta | no | no |
| 0x00388AB0 | (sin nombre) | - | si | no |
| 0x00388BF0 | (sin nombre) | - | si | no |
| 0x00388C20 | (sin nombre) | - | si | no |
| 0x00388DE0 | (sin nombre) | - | si | no |
| 0x00389120 | (sin nombre) | - | si | no |
| 0x003892D0 | (sin nombre) | - | si | no |
| 0x00389410 | (sin nombre) | - | si | no |
| 0x0038B9D0 | (sin nombre) | - | si | no |
| 0x0038D850 | (sin nombre) | - | si | no |
| 0x0038E7B0 | (sin nombre) | - | si | no |
| 0x0038ED50 | (sin nombre) | - | si | no |
| 0x0038FE20 | (sin nombre) | - | si | no |
| 0x00393420 | (sin nombre) | - | si | no |
| 0x00393810 | memory_card_load_file_00393810 | alta | no | no |
| 0x003938B0 | save_data_is_valid_003938B0 | alta | no | no |
| 0x00393A50 | save_data_init_00393A50 | alta | no | no |
| 0x00393AB0 | save_data_unlock_by_event_00393AB0 | alta | no | no |
| 0x003957A0 | save_data_collection_percent_003957A0 | alta | si | no |
| 0x00395A80 | (sin nombre) | - | si | no |
| 0x003960C0 | (sin nombre) | - | si | no |
| 0x00398120 | (sin nombre) | - | si | no |
| 0x00398BA0 | (sin nombre) | - | si | no |
| 0x00398F50 | (sin nombre) | - | si | no |
| 0x0039A0B0 | (sin nombre) | - | si | no |
| 0x0039ACC0 | (sin nombre) | - | si | no |
| 0x0039B290 | (sin nombre) | - | si | no |
| 0x0039BB50 | (sin nombre) | - | si | no |
| 0x0039BCE0 | (sin nombre) | - | si | no |
| 0x0039BE60 | (sin nombre) | - | si | no |
| 0x0039D990 | (sin nombre) | - | si | no |
| 0x0039DF20 | (sin nombre) | - | si | no |
| 0x0039E610 | (sin nombre) | - | si | no |
| 0x0039F390 | (sin nombre) | - | si | no |
| 0x0039F710 | (sin nombre) | - | si | no |
| 0x0039FA60 | (sin nombre) | - | si | no |
| 0x003A0470 | (sin nombre) | - | si | no |
| 0x003A07C0 | (sin nombre) | - | si | no |
| 0x003A1200 | (sin nombre) | - | si | no |
| 0x003A1570 | (sin nombre) | - | si | no |
| 0x003A19F0 | (sin nombre) | - | si | no |
| 0x003A1F50 | (sin nombre) | - | si | no |
| 0x003A22A0 | (sin nombre) | - | si | no |
| 0x003A25F0 | (sin nombre) | - | si | no |
| 0x003A2B00 | (sin nombre) | - | si | no |
| 0x003A2E50 | (sin nombre) | - | si | no |
| 0x003A33C0 | (sin nombre) | - | si | no |
| 0x003A3700 | (sin nombre) | - | si | no |
| 0x003A3960 | (sin nombre) | - | si | no |
| 0x003A3DA0 | (sin nombre) | - | si | no |
| 0x003A40F0 | (sin nombre) | - | si | no |
| 0x003A4870 | (sin nombre) | - | si | no |
| 0x003A4DA0 | (sin nombre) | - | si | no |
| 0x003A5170 | (sin nombre) | - | si | no |
| 0x003A54C0 | (sin nombre) | - | si | no |
| 0x003A5720 | (sin nombre) | - | si | no |
| 0x003A6480 | (sin nombre) | - | si | no |
| 0x003A6950 | (sin nombre) | - | si | no |
| 0x003A6CA0 | (sin nombre) | - | si | no |
| 0x003A7310 | (sin nombre) | - | si | no |
| 0x003A75D0 | (sin nombre) | - | si | no |
| 0x003A77E0 | (sin nombre) | - | si | no |
| 0x003A8790 | (sin nombre) | - | si | no |
| 0x003A9C10 | (sin nombre) | - | si | no |
| 0x003AB580 | (sin nombre) | - | si | no |
| 0x003AB940 | (sin nombre) | - | si | no |
| 0x003AB950 | (sin nombre) | - | si | no |
| 0x003AC400 | (sin nombre) | - | si | no |
| 0x003ADD10 | resource_set_load_003ADD10 | alta | no | no |
| 0x003AE5A0 | iop_load_card_and_pad_modules_003AE5A0 | media | no | no |
| 0x003AEB50 | (sin nombre) | - | si | no |
| 0x003AF1D0 | (sin nombre) | - | si | no |
| 0x003AF530 | (sin nombre) | - | si | no |
| 0x003B0280 | (sin nombre) | - | si | no |
| 0x003B0870 | (sin nombre) | - | si | no |
| 0x003B1260 | (sin nombre) | - | si | no |
| 0x003B1890 | (sin nombre) | - | si | no |
| 0x003B2110 | (sin nombre) | - | si | no |
| 0x003B2180 | (sin nombre) | - | si | no |
| 0x003B2EB0 | (sin nombre) | - | si | no |
| 0x003B6210 | (sin nombre) | - | si | no |
| 0x003B7DF0 | (sin nombre) | - | si | no |
| 0x003B8A20 | (sin nombre) | - | si | no |
| 0x003B9900 | (sin nombre) | - | si | no |
| 0x003BA0E0 | (sin nombre) | - | si | no |
| 0x003BA410 | (sin nombre) | - | si | no |
| 0x003BA710 | (sin nombre) | - | si | no |
| 0x003BAEE0 | (sin nombre) | - | si | no |
| 0x003BB2B0 | (sin nombre) | - | si | no |
| 0x003BB640 | (sin nombre) | - | si | no |
| 0x003BF460 | (sin nombre) | - | si | no |
| 0x003C09A0 | fight_camera_mode_01_wait_003C09A0 | alta | no | no |
| 0x003C0A30 | fight_camera_mode_09_closeup_003C0A30 | alta | si | no |
| 0x003C1150 | (sin nombre) | - | si | no |
| 0x003C1280 | fight_camera_start_closeup_003C1280 | alta | no | no |
| 0x003C1AD0 | fight_camera_request_closeup_003C1AD0 | alta | no | no |
| 0x003C3460 | (sin nombre) | - | si | no |
| 0x003C37D0 | (sin nombre) | - | si | no |
| 0x003C3810 | (sin nombre) | - | si | no |
| 0x003C38B0 | (sin nombre) | - | si | no |
| 0x003D3F50 | (sin nombre) | - | si | no |
| 0x003D47E0 | (sin nombre) | - | si | no |
| 0x003D4E80 | (sin nombre) | - | si | no |
| 0x003D5068 | (sin nombre) | - | si | no |
| 0x00492F40 | (sin nombre) | - | si | no |
