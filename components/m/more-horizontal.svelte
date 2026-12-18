<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mpl46bcjr.css';
import '../../css/i/iphwh6h1s.css';
import '../../css/n/n5k6rnmnw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mpl46bcjr"/><path class="iphwh6h1s"/><path class="n5k6rnmnw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:more-horizontal" {...props}></Icon>
