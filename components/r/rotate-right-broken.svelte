<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kbcxhobmf.css';
import '../../css/i/i608u_blj.css';
import '../../css/f/fdt-obbsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kbcxhobmf"/><path class="i608u_blj"/><path class="fdt-obbsa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:rotate-right-broken" {...props}></Icon>
