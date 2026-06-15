################################################
# Dual Sensor RTSP Case Study
################################################
dual_sensor_rtsp_install_dir = case_studies_install_dir + '/dual_sensor_rtsp'
dual_sensor_rtsp_app_src = ['main.cpp']

# embedded RTSP server needs the gstreamer rtsp-server library
gst_rtsp_server_dep = dependency('gstreamer-rtsp-server-1.0', required : true)

executable('dual_sensor_rtsp_case_study',
  dual_sensor_rtsp_app_src,
  cpp_args : hailo_lib_args,
  dependencies : [libhailo_analytics_dep, gst_rtsp_server_dep],
  gnu_symbol_visibility : 'default',
  install: true,
  install_dir: dual_sensor_rtsp_install_dir,
)
