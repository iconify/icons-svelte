<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uz8t0yiof.css';
import '../../css/f/f9jykh60g.css';
import '../../css/s/s1zc9ibxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uz8t0yiof"/><path class="f9jykh60g"/><circle class="s1zc9ibxu"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:image-off" {...props}></Icon>
