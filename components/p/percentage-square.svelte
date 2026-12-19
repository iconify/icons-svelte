<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4giy5bta.css';
import '../../css/d/dxhf216bt.css';
import '../../css/t/t2mau4b5p.css';
import '../../css/b/btqmy897b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m4giy5bta"/><path class="dxhf216bt"/><path class="t2mau4b5p"/><path class="btqmy897b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:percentage-square" {...props}></Icon>
