<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/es2wxm_kd.css';
import '../../css/e/e7vdw55sl.css';
import '../../css/i/iccwyqbam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="es2wxm_kd"/><path class="e7vdw55sl"/><path class="iccwyqbam"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:receipt-minus" {...props}></Icon>
