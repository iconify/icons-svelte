<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/s/s4d3aymzl.css';
import '../../css/r/r7k2adb9d.css';
import '../../css/m/mdpnicb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="s4d3aymzl"/><path class="r7k2adb9d"/><path class="mdpnicb_b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:list-clock-duotone" {...props}></Icon>
