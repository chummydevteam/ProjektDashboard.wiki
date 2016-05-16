## Main Commons Tweaks

- So how does this all work? If you are an experienced themer, by now you should know that there is something called a commons framework that allows themers to have a unified package to call from, without repeating values. For example, you can call a value @*common:color/theme_color, from a package like com.android.systemui, and it can also be called from any other package. To set your theme up with dashboard, you must have these values in a values-v1 folder in /assets/overlays/common/res/values-v1/ in any file, as dashboard will use a higher level API to override your values.

- I have named the creative mode values to represent exactly what works where under what feature for dashboard. Note: YOU DON'T HAVE TO ADD ALL OF THESE if you don't want to. 

	<!--Framework Modifications-->

		<color name="creative_mode_accent">@android:color/white</color>
		<color name="creative_mode_accent_secondary">#ff777777</color>
		<color name="creative_mode_accent_light">#ff777777</color>
		<color name="creative_mode_app_background">#ff000000</color>
		<color name="creative_mode_light_background">#ffd7d7d7</color>
		<color name="creative_mode_dialog_color_dark">#bf000000</color>
		<color name="creative_mode_dialog_color_light">#bfeeeeee</color>
		<color name="creative_mode_main_color">#ff212021</color>
		<color name="creative_mode_notification_primary">#ffffffff</color>
		<color name="creative_mode_notification_secondary">#ffaeaeae</color>
		<color name="creative_mode_ripple">#4a777777</color>

	<!--Settings Modifications-->

		<color name="creative_mode_settings_icon_tint">@android:color/white</color>

	<!--SystemUI modifications-->

		<color name="creative_mode_qs_background_color">#cc000000</color>
		<color name="creative_mode_qs_header_color">#ff1f1f1f</color>
		<color name="creative_mode_qs_icon_color">#ffffffff</color>
		<color name="creative_mode_qs_icon_color_disabled">#4dffffff</color>
		<color name="creative_mode_qs_tile_text">@android:color/white</color>
		<color name="creative_mode_notification_background">#e6212021</color>

## Framework Tweaks

