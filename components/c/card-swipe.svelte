<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/abbh4rbnw.css';
import '../../css/f/f8-_jtb7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="abbh4rbnw"/><line x1="2.5" x2="21.5" y1="6.5" y2="6.5"/><line x1="4.5" x2="19.25" y1="19.25" y2="19.25"/><path class="f8-_jtb7t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:card-swipe" {...props}></Icon>
