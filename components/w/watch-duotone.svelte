<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ypvkfgblx.css';
import '../../css/w/wp00pebcc.css';
import '../../css/l/l3tkrzbjz.css';
import '../../css/v/v8d0sx5wa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ypvkfgblx"/><path class="wp00pebcc"/><path class="l3tkrzbjz"/><path class="v8d0sx5wa"/><path class="ypvkfgblx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:watch-duotone" {...props}></Icon>
