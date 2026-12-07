<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ld0u3ybja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ld0u3ybja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:developmentcontainers" {...props}></Icon>
