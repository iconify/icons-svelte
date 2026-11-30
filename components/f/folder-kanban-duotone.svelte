<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kdhzq9elx.css';
import '../../css/e/emd5ykbgi.css';
import '../../css/c/czbajl16t.css';
import '../../css/m/mz75cjjye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kdhzq9elx"/><path class="kdhzq9elx"/><path class="emd5ykbgi"/><path class="czbajl16t"/><path class="mz75cjjye"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-kanban-duotone" {...props}></Icon>
