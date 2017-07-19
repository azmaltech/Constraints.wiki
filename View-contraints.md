import UIKit
// contraints always at last
class ViewController: UIViewController {
    
    let redView: UIView = {
        
        let view = UIView()
        view.translatesAutoresizingMaskIntoConstraints = false
        view.backgroundColor = .green
        return view
    }()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        setupViews()
        setupAutoLayout()
    }
    
    func setupViews() {
        
        view.backgroundColor = .white
        view.addSubview(redView)
    }
    
    func setupAutoLayout() {
        
        // Available from iOS 9 commonly known as Anchoring System for AutoLayout...
        redView.leftAnchor.constraint(equalTo: view.leftAnchor, constant: 20).isActive = true
        redView.rightAnchor.constraint(equalTo: view.rightAnchor, constant: -20).isActive = true
        
//        redView.centerYAnchor.constraint(equalTo: view.centerYAnchor).isActive = true
//        redView.heightAnchor.constraint(equalToConstant: 100).isActive = true
        
        // You can also modified above last two lines as follows by commenting above & uncommenting below lines...
         redView.topAnchor.constraint(equalTo: view.topAnchor, constant: 80).isActive = true
         redView.bottomAnchor.constraint(equalTo: view.bottomAnchor).isActive = true
    }
}
