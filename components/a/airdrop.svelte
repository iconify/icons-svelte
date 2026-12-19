<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vrlh4gbvj.css';
import '../../css/i/ivabj7jhk.css';
import '../../css/e/efe4r7myc.css';
import '../../css/j/j2yjfnjgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vrlh4gbvj"/><path class="ivabj7jhk"/><path class="efe4r7myc"/><path class="j2yjfnjgd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airdrop" {...props}></Icon>
