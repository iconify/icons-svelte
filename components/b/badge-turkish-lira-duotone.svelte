<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a6hi74w5p.css';
import '../../css/b/b3-i21bbl.css';
import '../../css/d/d1yvj5bjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a6hi74w5p"/><path class="b3-i21bbl"/><path class="d1yvj5bjp"/><path class="a6hi74w5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-turkish-lira-duotone" {...props}></Icon>
