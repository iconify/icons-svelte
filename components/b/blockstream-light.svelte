<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/u/u3t7gh2cg.css';
import '../../css/l/lp8n5f0mi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":209,"height":209};
const content = `<g class="ft5dv1b6b"><path class="u3t7gh2cg"/><path class="lp8n5f0mi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:blockstream-light" {...props}></Icon>
