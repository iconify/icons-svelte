<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r8bkt9a7e.css';
import '../../css/e/e08wmbcks.css';
import '../../css/e/ej-r0f01k.css';
import '../../css/y/yyswytbkd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r8bkt9a7e"/><path class="e08wmbcks"/><path class="ej-r0f01k"/><path class="yyswytbkd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rotate-ccw-duotone" {...props}></Icon>
