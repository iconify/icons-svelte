<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/apiw5qbyf.css';
import '../../css/t/t5p775f_c.css';
import '../../css/w/wj-sklbxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="apiw5qbyf"/><path class="t5p775f_c"/><path class="wj-sklbxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:database" {...props}></Icon>
