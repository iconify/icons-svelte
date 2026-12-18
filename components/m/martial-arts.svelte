<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rf5mkcmly.css';
import '../../css/m/mc0xsbc8v.css';
import '../../css/a/arc4vc-zt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rf5mkcmly"/><rect class="mc0xsbc8v"/><path class="arc4vc-zt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:martial-arts" {...props}></Icon>
