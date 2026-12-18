<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hjrimdb0k.css';
import '../../css/n/nj5-45m0n.css';
import '../../css/u/uza_8ubkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hjrimdb0k"/><rect class="nj5-45m0n"/><rect class="uza_8ubkc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:row-grid" {...props}></Icon>
