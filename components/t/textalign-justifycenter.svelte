<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f9j156bja.css';
import '../../css/v/v3dl4wbol.css';
import '../../css/f/fedpg_vtg.css';
import '../../css/q/q9be_p_mu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f9j156bja"/><path class="v3dl4wbol"/><path class="fedpg_vtg"/><path class="q9be_p_mu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-justifycenter" {...props}></Icon>
