<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yfko7kpar.css';
import '../../css/g/gn40vmbpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yfko7kpar"/><path class="gn40vmbpa"/><line x1="11" x2="13" y1="17.25" y2="17.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:alien" {...props}></Icon>
