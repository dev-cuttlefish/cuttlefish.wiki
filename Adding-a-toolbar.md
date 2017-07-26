In this tutorial you will learn how to add a create a new toolbar, add it to the rest of the Cuttlefish toolbars, and how to link it to the View menu so that it can be hidden/shown by the users.

First off, lets create the toolbar. It should be placed in the ch.ethz.sg.cuttlefish.toolbars package and it needs to implement the AbstractToolbar abstract class:

`  package ch.ethz.sg.cuttlefish.gui2.toolbars;`
`  `
`  import javax.swing.JButton;`
`  `
`  import ch.ethz.sg.cuttlefish.gui2.NetworkPanel;`
`  `
`  public class DummyToolbar extends AbstractToolbar {`
`     public DummyToolbar(NetworkPanel networkPanel) {`
`        super(networkPanel);`
`        this.add(new JButton("Dummy button"));`
`     }`
`  }`

Next, we add the toolbar to the CuttlefishToolbars class. You can create a private DummyToolbar so that you can have access to the dummy toolbar later on, in the constructor initialize the dummy toolbar and add it to the JPanel. You can also create a getter for the dummy toolbar. All this is given in the code below:

`  public class CuttlefishToolbars extends JPanel {`
`  `
`     ...`
`     private DummyToolbar dummyToolbar;`
`     `
`     public CuttlefishToolbars(NetworkPanel networkPanel) {`
`        ...`
`        dummyToolbar = new DummyToolbar(networkPanel);`
`        this.add(dummyToolbar);`
`        ...`
`     }`
`   `
`     public DummyToolbar getDummyToolbar() {`
`        return dummyToolbar;`
`     }`

Now, if you start Cuttlefish you will see the toolbar. We still need to include the toolbar to the View menu so that we can show it and hide it whenever we want to do so.

You need to add a new Checkbox menu item to the View menu and include an item listener, which will show/hide the toolbar depending on whether the checkbox is checked or not. This is shown with the following code:

`  public class ViewMenu extends AbstractMenu implements ItemListener, Observer{    `
`     ...`
`     JCheckBoxMenuItem dummyToolbarCheckbox;`
`  `
`     private void initialize() {       ...`
`        ...`
`        dummyToolbarCheckbox = new JCheckBoxMenuItem("Dummy toolbar");`
`        ...`
`        `
`        dummyToolbarCheckbox.addItemListener(this);`
`        ...`
`        this.add(dummyToolbarCheckbox);        `
`  `
`     @Override`
`     public void itemStateChanged(ItemEvent e) {`
`        if (e.getItem() == mouseToolbarCheckbox) {`
`           ...`
`        } else if(e.getItem() == dummyToolbarCheckbox) {`
`           toolbars.getDummyToolbar().setVisible(dummyToolbarCheckbox.getState());`
`        else {`
`           ...`
`        }`
`     }`
`  `
`     @Override`
`     public void update(Subject o) {`
`        if(o instanceof MouseToolbar) {`
`           mouseToolbarCheckbox.setSelected( ((MouseToolbar)o).isVisible() );`
`        ...`
`        } else if(o instanceof DummyToolbar) {`
`           dummyToolbarCheckbox.setSelected(((DummyToolbar)o).isVisible() );`
`        ...`
`        }`
`     }`

That's all. New we have the new toolbar added to cuttlefish, and it also appears in the ViewMenu so that we can hide it if we want.
