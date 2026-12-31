<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/raa67kbpy.css';
import '../../css/o/o8t-r2gha.css';
import '../../css/l/lgpc70bvo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="raa67kbpy"/><path class="o8t-r2gha"/><path class="lgpc70bvo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:paraview" {...props}></Icon>
