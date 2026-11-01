The FPS counter being wrong is a bug with some apps, and I couldn't yet pinpoint why some games show the wrong FPS. 
Android is a bit special because OpenGL apps don't get the full GPU framebuffer, Android runs with it, so the FPS counter needs to find a surface to measure the FPS of. Sometimes it picks the wrong one, and I don't yet know why. 

Also note that the performance overlay itself forces the app to be in non-exclusive fullscreen and impacts the performance on its own.