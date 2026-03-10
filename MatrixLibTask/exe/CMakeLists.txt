# Минимальная версия CMake, необходимая для работы этого скрипта
cmake_minimum_required(VERSION 3.10)

# Название проекта 
project(MatrixUserExe)

# Указываем, что используем стандарт C++17 (так как библиотека собрана с ним)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Тип сборки (Debug или Release)
set(CMAKE_BUILD_TYPE Debug)

# Задаём переменную, содержащую путь к папке, где лежат файлы библиотеки (и .dll, и .lib)
# ${CMAKE_CURRENT_SOURCE_DIR} указывает на текущую папку, где лежит этот CMakeLists.txt (т.е. exe/)
set(MATRIX_LIB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/libs/matrixlib)
message(STATUS "MATRIX_LIB_DIR = ${MATRIX_LIB_DIR}")
# Объявляем импортированную библиотеку (то есть библиотеку, которая уже существует и не будет собираться заново)
# SHARED означает, что это динамическая библиотека, IMPORTED – что она готовая
add_library(matrixlib SHARED IMPORTED)

# Указываем свойства для этой импортированной библиотеки:
# IMPORTED_LOCATION – путь к импортной библиотеке (.lib), которая нужна на этапе линковки.
# Для разных конфигураций (Debug, Release) можно указывать разные пути, но здесь ограничимся общим.
set_target_properties(matrixlib PROPERTIES
    IMPORTED_IMPLIB ${MATRIX_LIB_DIR}/shared-matrixlib.lib
    IMPORTED_LOCATION ${MATRIX_LIB_DIR}/shared-matrixlib.dll
)



# Добавляем исполняемый файл из исходника main.cpp
add_executable(matrix_user_exe main.cpp)

# Линкуем наш исполняемый файл с импортированной библиотекой matrixlib
# PRIVATE означает, что зависимость используется только при сборке этой цели
target_link_libraries(matrix_user_exe PRIVATE matrixlib)

# Чтобы при запуске программы она находила DLL, добавим команду, которая копирует DLL
# в выходную папку с исполняемым файлом. Это выполнится после сборки цели matrix_user_exe.
add_custom_command(TARGET matrix_user_exe POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${MATRIX_LIB_DIR}/shared-matrixlib.dll   # откуда копируем
        $<TARGET_FILE_DIR:matrix_user_exe>       # куда копируем (папка, где лежит .exe)
    COMMENT "Copying shared-matrixlib.dll to executable directory"
)

