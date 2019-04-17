```
frappe.ui.form.on("Purchase Order Item", {
  item_code: function(frm,cdt,cdn) {
    var d = locals[cdt][cdn];
    frappe.model.with_doc("Item",d.item_code,function() {
      var tabletransfer = frappe.model.get_doc("Item",d.item_code);
      $.each(tabletransfer.qa_codes, function(index, row) {
        d = frm.add_child("quality_codes");
        d.code = row.code;
        d.description = row.description;
      });
    });
  }
});
```