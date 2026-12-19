<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pn9d1jbtx.css';
import '../../css/t/tc5oybbln.css';
import '../../css/d/d_ke-dnmg.css';
import '../../css/u/udwpsccib.css';
import '../../css/o/odlh506ks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pn9d1jbtx"/><path class="tc5oybbln"/><path class="d_ke-dnmg"/><path class="udwpsccib"/><path class="odlh506ks"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:eraser-broken" {...props}></Icon>
