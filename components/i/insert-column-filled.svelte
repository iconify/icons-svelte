<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kgd_07qjh.css';
import '../../css/g/geu8e_c9z.css';
import '../../css/t/tjff8zbtd.css';
import '../../css/m/mok4xybpm.css';
import '../../css/g/gdu42ackr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kgd_07qjh"/><path class="geu8e_c9z"/><path class="tjff8zbtd"/><path class="mok4xybpm"/><path class="gdu42ackr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:insert-column-filled" {...props}></Icon>
