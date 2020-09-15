<h3>The „Hello World“ of the Sandbox engine.</h3>

```Java
package com.programm.sandbox.tests.wiki;

import com.programm.sandbox.Sandbox;
import com.programm.sandbox.tests.SandboxHelloWorld;

public class SimplestTest {
    
    public static void main(String[] args) {
        Sandbox.run(SandboxHelloWorld.class);
    }

}

```