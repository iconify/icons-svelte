<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e7ygwuj1h.css';
import '../../css/z/zd83vgbqc.css';
import '../../css/p/ptm4a3b-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e7ygwuj1h"/><path class="zd83vgbqc"/><path class="ptm4a3b-l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:columns-unbalanced" {...props}></Icon>
