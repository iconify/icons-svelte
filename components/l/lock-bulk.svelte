<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/maat_2bpl.css';
import '../../css/o/of0299brt.css';
import '../../css/f/fc3zpeb3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="maat_2bpl"/><path class="of0299brt"/><path class="fc3zpeb3f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lock-bulk" {...props}></Icon>
