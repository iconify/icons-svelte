<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/zfuma910l.css';
import '../../css/w/we013mbpk.css';
import '../../css/o/of52wgbuj.css';
import '../../css/j/jrqq-cb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zfuma910l"/><path class="we013mbpk"/><path class="of52wgbuj"/><path class="jrqq-cb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar-decreasing" {...props}></Icon>
