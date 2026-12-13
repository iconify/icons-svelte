<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p90pa-l-f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t4gobb86i.css';
import '../../css/q/qbeah7bvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p90pa-l-f secondary"/><g class="dt0cm9dhy primary"><path class="t4gobb86i"/><path class="qbeah7bvh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:anthropic-duo" {...props}></Icon>
