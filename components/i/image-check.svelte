<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/h-u9ngbpy.css';
import '../../css/f/f7rg7mb1y.css';
import '../../css/t/tgic7sbbo.css';
import '../../css/u/u3uu5ybwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="h-u9ngbpy"/><path class="f7rg7mb1y"/><path class="tgic7sbbo"/><path class="u3uu5ybwn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:image-check" {...props}></Icon>
