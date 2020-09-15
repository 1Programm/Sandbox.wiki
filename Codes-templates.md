<h3>SandboxHelloWorld.java</h3>

```Java
package com.programm.sandbox.tests;

import com.programm.sandbox.gfx.ui.UiConstants;
import com.programm.sandbox.gfx.ui.UiManager;
import com.programm.sandbox.gfx.ui.UiTextLabel;
import com.programm.sandbox.SandboxApp;
import com.programm.sandbox.SceneManager;
import com.programm.sandbox.Scene;

public class SandboxHelloWorld extends SandboxApp {

    public static final String SCENE = „sandboxHelloWorldScene“;

    @Override
    public SceneManager init(SceneManager manager) {
        Scene scene = manager.createAndRegisterScene(SCENE);
        manager.setInitialScene(SCENE);

        UiManager ui = manager.getUiForScene(scene);
        ui.add(new UiTextLabel(„Hello World!“), UiConstants.CENTER);
        
        return manager;
    }

}

```