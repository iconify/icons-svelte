<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o9f4k62_x.css';
import '../../css/s/s4io2fpql.css';
import '../../css/k/kdd0ltbfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o9f4k62_x"/><path class="s4io2fpql"/><path class="kdd0ltbfg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rotate-cw-square" {...props}></Icon>
