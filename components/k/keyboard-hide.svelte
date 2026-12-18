<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hpp3om-ga.css';
import '../../css/s/s5r-k5fvj.css';
import '../../css/y/y0_bvwban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hpp3om-ga"/><path class="s5r-k5fvj"/><line x1="8" x2="16" y1="11" y2="11"/><path class="y0_bvwban"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:keyboard-hide" {...props}></Icon>
