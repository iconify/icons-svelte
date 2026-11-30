<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jy9mvmxrh.css';
import '../../css/z/znyliiw1x.css';
import '../../css/x/xfleyxklg.css';
import '../../css/j/j-htu1e7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jy9mvmxrh"/><path class="znyliiw1x"/><path class="xfleyxklg"/><path class="j-htu1e7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-pin-house" {...props}></Icon>
