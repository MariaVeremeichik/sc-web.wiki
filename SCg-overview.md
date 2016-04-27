##Инструкция по возможностям scg компонента пользовательского интерфейса 
   
*  **Переход в режим SCg редактора**  
       Старт происходит начальноной страницы ostis.
![main_page](https://cloud.githubusercontent.com/assets/15002134/14764312/160d980a-09bc-11e6-92dc-1243eb4f7f5c.jpg)


Для того, чтобы перейти в режим SCg редактора, необходимо кликнуть левой кнопкой мыши по иконке с изображением ![switch_scg_scs](https://cloud.githubusercontent.com/assets/15002134/14764344/229fc4ca-09bd-11e6-9856-4f02e1fbe0ec.jpg).
  После клика выпадет меню, которое будет содержать одним из пунктов строку с надписью SCg.

   ![enter-scg jpg](https://cloud.githubusercontent.com/assets/15002134/14833928/48f62c5a-0c0a-11e6-9b13-282c3b756a12.png)  
Для перехода в режим SCg редактора необходимо кликнуть по строке с надписью SCg.

Произошел переход в режим SCg редактора.   Выглядит он следующим образом:  
![scg-interface](https://cloud.githubusercontent.com/assets/15002134/14764385/699c20d4-09be-11e6-803b-e5f2256006c2.jpg)

* **Обзор элементов управления SCg-редактора**  
    В левой части рабочего пространства находится панель инструментов для работы с SCg объектами. На ней присутствуют следующие элементы управления:   

  * ![keyboard](https://cloud.githubusercontent.com/assets/15002134/14769302/dc2da438-0a5e-11e6-8235-66e11bc9cc59.png) - отвечает за открытие и скрытие расширенной панели инструментов.  
  * ![tool-select](https://cloud.githubusercontent.com/assets/15002134/14769306/e56e5902-0a5e-11e6-8ad7-5db70b7259de.png) - отвечает за переключение курсора мыши в режим выделения/создания узлов/ установка однотипных элементов.
  * ![tool-pair](https://cloud.githubusercontent.com/assets/15002134/14769305/e3d501cc-0a5e-11e6-9dda-5a72d8eb08b5.png) - отвечает за переключение курсора мыши в режим создания SCg-дуг.  
  * ![tool-bus](https://cloud.githubusercontent.com/assets/15002134/14769303/df63a2f6-0a5e-11e6-83f6-930911bf4519.png) - отвечает за переключение курсора мыши в режим создания SCg-шин.  
  * ![tool-contour](https://cloud.githubusercontent.com/assets/15002134/14769331/4172b810-0a5f-11e6-8ae6-d516e2306f56.png) - отвечает за переключение курсора мыши в режим создания SCg-контура.
  * ![tool-link](https://cloud.githubusercontent.com/assets/15002134/14853427/2c51a2d4-0c94-11e6-86da-c16aeff16f99.png) - отвечает за переключение курсора в режим создания SCg-ссылок.
  * ![tool-delete](https://cloud.githubusercontent.com/assets/15002134/14769374/5984ccb8-0a5f-11e6-8f47-4a1ba4250e40.png) - отвечает за скрытие выделенного SCg-объекта с поля SCg редактора. 
  * ![tool-zoom-in](https://cloud.githubusercontent.com/assets/15002134/14769308/e93ca9d0-0a5e-11e6-91f7-bbb831f17dc6.png) - отвечает за масштабирование изображения(увеличивает картинку).
  * ![tool-zoom-out](https://cloud.githubusercontent.com/assets/15002134/14769309/eb0178a4-0a5e-11e6-83f4-d860d7510124.png)-отвечает за масштабирование изображения(уменьшает картинку).
  * ![tool-integrate](https://cloud.githubusercontent.com/assets/15002134/14853423/2c4a5b46-0c94-11e6-8bd4-d0ecd2cb3e59.png) - отвечает за занесение добавленной информации в базу знаний.
  * ![tool-open](https://cloud.githubusercontent.com/assets/15002134/14853425/2c4df5ee-0c94-11e6-97b1-61c4cf780712.png) - отвечает за открытие файла для редактирования в SCg-редакторе.    


   При создании нового объекта в панели инструментов появляются и становятся доступными следующие кнопки:
 
  * ![tool-undo](https://cloud.githubusercontent.com/assets/15002134/14853422/2c47c9ee-0c94-11e6-990a-4d726bce205c.png) - отвечает за отмену совершенного действия.    
  * ![tool-redo](https://cloud.githubusercontent.com/assets/15002134/14853424/2c4d17a0-0c94-11e6-88ad-babe46a35311.png) - отвечает за возврат отмененного совершённого действия.    
  * ![tool-change-idtf](https://cloud.githubusercontent.com/assets/15002134/14769411/4d2af0ea-0a60-11e6-9604-c600298d14e6.png)-отвечает за задание идентификатора SCg-узлу/SCg-контуру.
  * ![tool-change-type](https://cloud.githubusercontent.com/assets/15002134/14853419/2c2c78ba-0c94-11e6-9aac-8dc128d0322c.png) - отвечает за изменение типа SCg-узла/SCg-дуги.
  * ![tool-set-content](https://cloud.githubusercontent.com/assets/15002134/14853426/2c4e1b1e-0c94-11e6-86d6-ac24dba8e75d.png) - отвечает за задание содержимого SCg-ссылки.  
  

   В центральной части SCg-редактора находится поле редактирования, которое служит для отображения существующих SCg-объектов, а также для создания новых SCg-объектов.
Выглядит оно следующим образом:       

    ![field](https://cloud.githubusercontent.com/assets/15002134/14834160/9a8b786c-0c0b-11e6-9257-59b149ca5349.png)    

    Слева, в левой части экрана находится история посещений, которая помогает быстрее найти понятия, которые уже были посещены за текущий сеанс:
![default](https://cloud.githubusercontent.com/assets/15002134/14835023/537a79aa-0c10-11e6-968c-593a794b08e6.png)


Также в SCg-редакторе для ускорения процесса обработки зарезервированы горячие клавиши. Ниже в таблице представлен список, сопоставляющий комбинации клавиш с действиями:    
![default](https://cloud.githubusercontent.com/assets/15002134/14771091/c3690ac6-0a88-11e6-9e66-bdbb72e641b7.png)


