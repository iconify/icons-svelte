<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/ljzt98bcb.css';
import '../../css/n/n7hnbybag.css';
import '../../css/a/ab-dk5rqb.css';
import '../../css/i/i58vyeb_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ljzt98bcb"/><path class="n7hnbybag"/><path class="ab-dk5rqb"/><path class="i58vyeb_g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microphone-slash-bulk" {...props}></Icon>
