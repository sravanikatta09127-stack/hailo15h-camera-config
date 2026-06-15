################################################
# Dual Sensor RTSP + Audio (Sensor0 only)
################################################

dual_sensor_rtsp_audio_sensor0_audio_install_dir = case_studies_install_dir + '/dual_sensor_rtsp_audio_sensor0_audio'

dual_sensor_rtsp_audio_sensor0_audio_app_src = ['main.cpp']

gst_rtsp_server_audio_dep = dependency('gstreamer-rtsp-server-1.0', required : true)

executable(
  'dual_sensor_rtsp_audio_sensor0_audio',
  dual_sensor_rtsp_audio_sensor0_audio_app_src,
  cpp_args : hailo_lib_args,
  dependencies : [libhailo_analytics_dep, gst_rtsp_server_audio_dep],
  gnu_symbol_visibility : 'default',
  install : true,
  install_dir : dual_sensor_rtsp_audio_sensor0_audio_install_dir,
)
