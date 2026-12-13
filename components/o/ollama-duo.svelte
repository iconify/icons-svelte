<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y1eexrhsi.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r2mjprbqo.css';
import '../../css/a/aig9m9qwo.css';
import '../../css/u/ug7h--b1p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary y1eexrhsi"/><g class="dt0cm9dhy primary"><path class="r2mjprbqo"/><path class="aig9m9qwo"/><path class="ug7h--b1p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:ollama-duo" {...props}></Icon>
