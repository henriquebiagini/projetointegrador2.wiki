# Desenvolvimento Controller + Login

Menu principal:
* [Diagrama de caso de uso geral](https://github.com/henriquebiagini/projetointegrador2/wiki/Caso-de-uso---vis%C3%A3o-geral) 
* [Telas](https://github.com/henriquebiagini/projetointegrador2/wiki/Imagens)
* [Diagrama de entidade e relacionamento](https://github.com/henriquebiagini/projetointegrador2/wiki/Diagrama-Entidade-e-Relacionamento)
* [Diagrama de sequência](https://github.com/henriquebiagini/projetointegrador2/wiki/Diagrama-de-Sequ%C3%AAncia-(2-Casos-de-Uso))
* [Diagrama de classe](https://github.com/henriquebiagini/projetointegrador2/wiki/Diagrama--de-Classe)
* [Desenvolvimento - model DAO](https://github.com/henriquebiagini/projetointegrador2/wiki/Desenvolvimento-Model---DAO)
* [Desenvolvimento - Controller login](https://github.com/henriquebiagini/projetointegrador2/wiki/Desenvolvimento-Controller---Login)

`<?php
// app/Controller/UsersController.php
class UsersController extends AppController {


    public function beforeFilter() {
        parent::beforeFilter();
        //$this->Auth->allow('add'); // Permitindo que os usuários se registrem
    }

    public function login() {
        $this->layout = 'login';
        if ($this->Auth->login()) {
            $this->Session->write('empresa', $this->request->data['User']['empresa']);
            $this->redirect(array('controller' => 'dashboards', 'action' => 'index'));
        } else {
            //$this->Flash->error(__('Invalid username or password, try again'));
        }
    }

    public function logout() {
        $this->redirect($this->Auth->logout());
    }

    public function index() {
        $this->User->recursive = 0;
        $listaUsuarios = $this->User->find('all',array(
            'conditions' => 'User.status = 1',
            'recursive' => -1
        ));
        //self::getNecessidade();
        $this->set(compact('listaUsuarios'));
    }

    public function view($id = null) {
        if (!$this->User->exists($id)) {
            throw new NotFoundException(__('Invalid user'));
        }
        $this->set('user', $this->User->findById($id));
    }

    public function add() {
        if ($this->request->is('post')) {
            $this->User->create();
            $this->User->set('status', 1);

            if ($this->User->save($this->request->data)) {
                $this->Session->setFlash('Usuário salvo com sucesso!','success');
                $this->redirect(array('action' => 'index'));
            } else {
                $this->Flash->error(__('Usuário não pode ser salvo, tente novamente.'));
            }
        }
    }

    public function edit($id = null) {
        $this->layout = false;
        $this->User->id = $id;
        if (!$this->User->exists()) {
            throw new NotFoundException(__('Usuário inválido'));
        }
        if ($this->request->is('post') || $this->request->is('put')) {
            if ($this->User->save($this->request->data)) {
                $this->Session->setFlash('Usuário editado com sucesso!','success');
                $this->redirect(array('action' => 'index'));
            } else {
                $this->Flash->error(__('The user could not be saved. Please, try again.'));
            }
        } else {
            $this->request->data = $this->User->findById($id);
            unset($this->request->data['User']['password']);
        }
    }

    function delete($id = null) {
        $this->User->id = $id;
        if (!$this->User->exists()) {
            throw new NotFoundException(__('Usuário não existe'));
        }

        if ($this->User->save(array('User' => array('status' => 0)))) {
            $this->Flash->success('Usuário foi excluido.');
        } else {
            $this->Flash->success('Ocorreu um erro ao tentar excluir o usuário');
        }
        $this->redirect(array('action' => 'index'));
    }
}
?>`