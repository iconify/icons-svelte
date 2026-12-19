<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cvxyg5bxb.css';
import '../../css/l/l6ftnfdib.css';
import '../../css/i/i33lhti_c.css';
import '../../css/a/ae5hwbcwp.css';
import '../../css/c/cn9id3bhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cvxyg5bxb"/><path class="l6ftnfdib"/><path class="i33lhti_c"/><path class="ae5hwbcwp"/><path class="cn9id3bhc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:alarm-outline" {...props}></Icon>
