<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ifgjlnb3c.css';
import '../../css/t/t-bk_fwma.css';
import '../../css/m/mhrdqc5az.css';
import '../../css/l/l5skbk4au.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ifgjlnb3c"/><path class="t-bk_fwma"/><path class="mhrdqc5az"/><path class="l5skbk4au"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:hourglass-2" {...props}></Icon>
