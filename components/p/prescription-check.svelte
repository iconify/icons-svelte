<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uhqmnbc9b.css';
import '../../css/c/crbsdq5tp.css';
import '../../css/i/ij_ahpbdc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uhqmnbc9b"/><path class="crbsdq5tp"/><line x1="13.25" x2="10.25" y1="10.75" y2="14"/><path class="ij_ahpbdc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:prescription-check" {...props}></Icon>
