## Clases en C++

Ejemplo de definición de clase (.h):

```C++
#ifndef TIME_H //si no esta definido, definir la cabecera (en caso contrario, no)
#define TIME_H //definir la cabecera.

class Time {
public:
  Time(); // constructor
  void setTime (int, int, int); // set hour, minute and second
  void printUniversal () const; // print time in univ. format
  void printStandard () const; // print time in stand. format
private:
  unsigned int hour; // 0 - 23 (24-hour clock format)
  unsigned int minute; // 0 - 59
  unsigned int second; // 0 - 59
}; // end class Time
#endif
```

Ejemplo de implementación de clase (.cpp):
```C++
Time::Time() {} // constructor (special method)
void Time::setTime (int h, int m, int s) { // set new Time value
  if ((h >= 0 && h < 24) && (m >= 0 && m < 60) && (s >= 0 && s < 60)) { // validate hour, minute and second
    hour = h; minute = m; second = s;
  } else throw invalid_argument ("H, M or S was out of range" );
} // end function setTime
void Time::printUniversal() const { // print Time in (HH:MM:SS)
  cout << setfill( ’0’ ) << setw( 2 ) << hour << ":" << setw( 2 ) << minute << ":" << setw( 2 ) << second;
} // end function printUniversal
void Time::printStandard() const { // print Time in AM or PM
  cout << ((hour == 0 || hour == 12) ? 12 : hour % 12) << ":" << setfill(’0’) << setw(2) << minute << ":" << setw(2) << second << (hour < 12 ? " AM" : " PM");
} // end function printStandard
```
Programa principal (otro .cpp diferente):
```c++
int main() {
  Time t; // instantiate object t of class Time

  cout << "The initial universal time is "; 
  t.printUniversal(); // 00:00:00
  cout << "\nThe initial standard time is ";
  t.printStandard(); // 12:00:00 AM
  t.setTime( 13, 27, 6 ); // change time
  cout << "\n\nUniversal time after setTime is ";
  t.printUniversal(); // 13:27:06
  cout << "\nStandard time after setTime is ";
  t.printStandard(); // 1:27:06 PM // attempt to set the time with invalid values
  try {
    t.setTime( 99, 99, 99 ); // all values out of range
  } catch ( invalid_argument &e ) {
    cout << "\n\nException: " << e.what() << endl;
  } // end catch
}
```

Normalmente se separan los programas en: definiciones de clases --> con el .h, implementación de las clases --> conjunto de funciones propias de la clase, programa principal --> main(). Se pueden compilar y enlazar dos programas para crear un único programa ejecutable usando el comando:
```
g++ -o <ejecutable> <uno.cpp> <dos.cpp>
```