#
# this file is part of Maimonides Suite - advertisment/information player via embedded Raspberry Pi
#
# Copyright 2012-2019 by Joaquín Cuéllar <joa.cuellar (at) riseup (dot) net>.
#
# Maimonides Suite is free software: you can redistribute it and/or modify it under the terms of 
# the GNU General Public License as published by the Free Software Foundation, 
# either version 3 of the License, or (at your option) any later version.
#
# Maimonides Suite is distributed in the hope that it will 
# be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with Maimonides Suite.  
# If not, see <https://www.gnu.org/licenses/>.
#

PI-RPI: main.c
	gcc  -Wall -g -O2 -DCONFIGURADOR -o Maimo main.c main_win.c ../frontends/proyeccion.c ../frontends/proyeccion_vid.c ../backends/carga_biblioteca.c ../backends/carga_imagenes.c ../backends/carga_audio.c ../backends/carga_video.c ../frontends/progressbar.c ../common/pi_xml_parser.c -lgthread-2.0 `xml2-config --cflags` `pkg-config --cflags MagickWand gstreamer-0.10 gtk+-3.0 gmodule-export-2.0 gstreamer-interfaces-0.10` `pkg-config --libs MagickWand gstreamer-0.10 gtk+-3.0 gmodule-export-2.0 gstreamer-interfaces-0.10` `xml2-config --libs`

#	i586-mingw32msvc-cc  -Wall -g -O2 -o PI-CONFIG.exe main.c frontends/main_win.c frontends/proyeccion.c frontends/proyeccion_vid.c backends/carga_biblioteca.c backends/carga_imagenes.c backends/carga_audio.c backends/carga_video.c frontends/progressbar.c common/pi_xml_parser.c -lgthread-2.0 `xml2-config --cflags` `pkg-config --cflags MagickWand gstreamer-0.10 gtk+-3.0 gmodule-export-2.0 gstreamer-interfaces-0.10` `pkg-config --libs MagickWand gstreamer-0.10 gtk+-3.0 gmodule-export-2.0 gstreamer-interfaces-0.10` `xml2-config --libs`

#-Wl, -export-dynamic
