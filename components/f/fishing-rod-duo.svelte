<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oerlwhe4s.css';
import '../../css/t/t7c0pu8wk.css';
import '../../css/o/o35wdkbgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oerlwhe4s"/><path class="t7c0pu8wk wm-a"/><path class="o35wdkbgb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:fishing-rod-duo" {...props}></Icon>
