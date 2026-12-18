<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sx19cvbis.css';
import '../../css/u/u5v40dbxi.css';
import '../../css/z/z5d6ln6sf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sx19cvbis"/><line x1="3" x2="21" y1="21" y2="21"/><path class="u5v40dbxi"/><circle class="z5d6ln6sf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:door-open" {...props}></Icon>
