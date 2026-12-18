<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gqsl1dt8p.css';
import '../../css/v/vbclo2b2a.css';
import '../../css/n/nevnwm4_g.css';
import '../../css/s/s4je3_bof.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gqsl1dt8p"/><path class="vbclo2b2a"/><path class="nevnwm4_g"/><path class="s4je3_bof"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wallet-check" {...props}></Icon>
