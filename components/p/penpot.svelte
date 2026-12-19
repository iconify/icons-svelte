<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zsdpuv-vz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="zsdpuv-vz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:penpot" {...props}></Icon>
