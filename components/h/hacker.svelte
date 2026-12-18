<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/woorf284x.css';
import '../../css/c/c0w5lxb4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="woorf284x"/><path class="c0w5lxb4x"/><line x1="9.25" x2="14.75" y1="12.25" y2="12.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hacker" {...props}></Icon>
