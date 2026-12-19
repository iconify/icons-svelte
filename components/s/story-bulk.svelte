<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hhxdcdc6j.css';
import '../../css/n/nw8no6b5c.css';
import '../../css/r/rhrmivbbp.css';
import '../../css/g/gtjfv1btr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hhxdcdc6j"/><path class="nw8no6b5c"/><path class="rhrmivbbp"/><path class="gtjfv1btr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:story-bulk" {...props}></Icon>
