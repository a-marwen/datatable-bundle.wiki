# Why this bundle ?
Listing data using tables is a very frequent task that most applications needs and specialy the pluging [datatables](https://datatables.net/).
This bundle will help you write less code in an easy way, all you need to so is follow this seteps

# Step 1 : Create the dataTable class
```
use YOUR\Bundle\Entity\User;
use DataTableBundle\DataTable\AbstractDataTable;
use DataTableBundle\DataTable\DataTableBuilderInterface;
class UserDataTable extends AbstractDataTable
{
    public function buildDataTable(DataTableBuilderInterface $builder)
    {
        $builder
            ->add(
                'id',
                'string'
            )
            ->add(
                'username',
                'string'
            )
            ->add(
                'email,
                'string'
            )
        ;

        return $builder;

    }

    public function getEntity()
    {
        return User::class;
    }
}
```

# Step 2 : Create the twig
```
{% block stylesheets %}
    {{ parent() }}
    <link rel="stylesheet" href="https://cdn.datatables.net/1.10.6/css/jquery.dataTables.min.css" />
{% endblock %}
{% block body %}
<table id="user-list">
    <thead>
        <tr>
            <th>ID</th>
            <th>username</th>
            <th>email</th>
        </tr>
    </thead>
    <tbody>
    </tbody>
{% endblock %}
{% block javascripts %}
    {{ parent() }}
    <script src="https://cdn.datatables.net/1.10.6/js/jquery.dataTables.min.js"></script>

    <script>
        $(function() {
             // Setup - add a text input to each footer cell
    $('#user-list thead tr').clone(true).appendTo( '#user-list thead' );
    $('#user-list thead tr:eq(1) th').each( function (i) {
        var title = $(this).text();
        $(this).html( '<input type="text" placeholder="Search '+title+'" />' );

        $( 'input', this ).on( 'keyup change', function () {
            if ( table.column(i).search() !== this.value ) {
                table
                    .column(i)
                    .search( this.value )
                    .draw();
            }
        } );
    } );
           let table =  $('#user-list').DataTable({
                "processing": true,
                "serverSide": true,
                "ajax": "{{ path('list_users_ajax') }}",
                "sAjaxDataProp": "data",
                "pageLength": 10,
            });
        });
    </script>
{% endblock %}
```

# Step 3 : Create the ajax controller
```
/**
     * @Route("/list_users_ajax", name="list_users_ajax")
     */
    public function listAjaxAction(Request $request)
    {
        $users = $this->get('datatable_factory');
        return new Response(json_encode($users->create(UserDataTable::class, $request->query->all())));
    }
```