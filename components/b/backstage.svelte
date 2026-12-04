<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzwcc_y7o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="kzwcc_y7o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:backstage" {...props}></Icon>
