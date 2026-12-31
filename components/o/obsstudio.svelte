<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dg5_obbze.css';
import '../../css/g/g4afxdb8k.css';
import '../../css/l/lzfe2tbtn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="dg5_obbze"/><path class="g4afxdb8k"/><path class="lzfe2tbtn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:obsstudio" {...props}></Icon>
