<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0ohn2nme.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/ln3uxrb9h.css';
import '../../css/c/cpelftd5q.css';
import '../../css/q/q71selbya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary y0ohn2nme"/><g class="dt0cm9dhy primary"><path class="ln3uxrb9h"/><path class="cpelftd5q"/><path class="q71selbya"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vector-line-duo" {...props}></Icon>
