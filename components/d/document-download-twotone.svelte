<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/h/h1q120bim.css';
import '../../css/z/zoi56mtsx.css';
import '../../css/v/vrqe1fbxi.css';
import '../../css/n/noyz8j3kg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="n52mgrb1s"><path class="h1q120bim"/><path class="zoi56mtsx"/></g><path class="vrqe1fbxi"/><path class="noyz8j3kg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-download-twotone" {...props}></Icon>
