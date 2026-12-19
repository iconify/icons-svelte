<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/m/m9o1q6bzg.css';
import '../../css/i/ikmuwdbfh.css';
import '../../css/u/u6-m2sbky.css';
import '../../css/w/wcq1-2boe.css';
import '../../css/h/hw1tmeb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="m9o1q6bzg"/><path class="ikmuwdbfh"/></g><path class="u6-m2sbky"/><path class="wcq1-2boe"/><path class="hw1tmeb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:logout-duotone" {...props}></Icon>
