# Creating Shaders

Shaders are ways that we can cause the sprites of objects to render in different ways. Some examples you are most likely familliar with are the Jammed shader which is what is used to change the appearance of Jammed enemies, the Rainbow shader which is how Rainbow Chests have their animated texture, and the Paradox shader, which is what the Paradox character uses.

### Setup

Firstly, if you don't have it already, install [Shaderforge](https://acegikmo.com/shaderforge/) for Unity 2017.4.40, as it makes creating shaders actually bearable and this tutorial relies on it.

### Making the shader

Open Unity after installing Shaderforge and navigate to the tabs at the top and select Window > Shader Forge

![](<../.gitbook/assets/image (95).png>)

You will be met with a screen like this:

![](<../.gitbook/assets/image (233).png>)

Click "New Shader", then select "Sprite" (Note: this doesn't lock any features of ShaderForge, rather it is just a template for Sprites)&#x20;

You'll be met with a screen that looks like this:

![](<../.gitbook/assets/image (146).png>)

&#x20;While this may seem complex, there are only a few basic things that are required by the Shader to function with Gungeon's sprites:

![](<../.gitbook/assets/image (58).png>)

### Some Examples



This shader causes enemies to pulse an orange color over time.

![](<../.gitbook/assets/image (65).png>)

This one creates a cool-looking orb effect.

![](<../.gitbook/assets/image (287).png>)

![](<../.gitbook/assets/image (55).png>)
