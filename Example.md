# Example

*COMING SOON!*

Shader -> Renderer -> Camera -> Scene

```
#include <layz.h>

using namespace std;
using namespace layz;
using namespace graphics;

int main() {
   auto win = new Window("Flappy Bird", 640, 480);
   auto renderer = Renderer::getRenderer();
   EventData eventData;

   while (win->isRunning()) {
      renderer->clear();
      eventData = win->getEventData();

      // code

      win->onUpdate();
   }

   return 0;
}
```