<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/itx3qnt6r.css';
import '../../css/b/b9c-gibfl.css';
import '../../css/a/a7k_xbboi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="itx3qnt6r"/><path class="b9c-gibfl"/><line x1="17" x2="4.5" y1="17.5" y2="17.5"/><path class="a7k_xbboi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:decimal-decrease" {...props}></Icon>
