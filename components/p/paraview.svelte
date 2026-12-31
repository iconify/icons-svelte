<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/luez1ttbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="luez1ttbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:paraview" {...props}></Icon>
