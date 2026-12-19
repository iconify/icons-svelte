<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c0o54cxdc.css';
import '../../css/l/lg-d210nf.css';
import '../../css/s/scco54bfb.css';
import '../../css/g/gcvmejbpe.css';
import '../../css/n/n5ip8ubqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c0o54cxdc"/><path class="lg-d210nf"/><path class="scco54bfb"/><path class="gcvmejbpe"/><path class="n5ip8ubqx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-add-bold" {...props}></Icon>
