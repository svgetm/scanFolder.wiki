```
@Component(ScanFolderDbListener.NAME)
public class ScanFolderDbListener {
    public static final String NAME = "cmec_ScanFolderDbListener";

    @Inject
    private DataManager dataManager;


    private ListAttributes getListAtr(UUID id) {
        return dataManager.load(ListAttributes.class).id(id).view("listAttributes-view").one();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void beforeCommit(EntityChangedEvent<ListAttributes, UUID> event) {

        EntityChangedEvent.Type typeEvent = event.getType();
        if (typeEvent == EntityChangedEvent.Type.CREATED) {

           // business logic


        }
    }
}
```
