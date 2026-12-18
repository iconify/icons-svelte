<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jbu54bb5l.css';
import '../../css/v/vaozj0b5q.css';
import '../../css/i/ijmleut5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jbu54bb5l"/><rect class="vaozj0b5q"/><path class="ijmleut5h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:school-bell" {...props}></Icon>
