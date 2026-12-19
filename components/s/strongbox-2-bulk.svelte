<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tth3z9bhk.css';
import '../../css/a/akb0xccng.css';
import '../../css/l/l1cpfojfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tth3z9bhk"/><path class="akb0xccng"/><path class="l1cpfojfc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:strongbox-2-bulk" {...props}></Icon>
