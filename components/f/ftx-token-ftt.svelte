<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/l/l_1bgzbyu.css';
import '../../css/f/f45djb06t.css';
import '../../css/i/i2p61i-lw.css';
import '../../css/d/dlj8z8jpr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="l_1bgzbyu"/><path class="f45djb06t"/><path class="i2p61i-lw"/><path class="dlj8z8jpr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ftx-token-ftt" {...props}></Icon>
