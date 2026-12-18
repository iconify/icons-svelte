<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x1evjmb5x.css';
import '../../css/g/gkvi198sw.css';
import '../../css/e/evyb_jbbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x1evjmb5x"/><rect class="gkvi198sw"/><path class="evyb_jbbq"/><line x1="10.5" x2="6.5" y1="16.25" y2="16.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bunsen-burner" {...props}></Icon>
