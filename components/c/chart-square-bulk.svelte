<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tth3z9bhk.css';
import '../../css/h/h2s29pdfv.css';
import '../../css/i/ixjldabqy.css';
import '../../css/i/i5t2zabqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tth3z9bhk"/><path class="h2s29pdfv"/><path class="ixjldabqy"/><path class="i5t2zabqv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-square-bulk" {...props}></Icon>
