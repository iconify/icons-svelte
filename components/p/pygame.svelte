<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y13wbxbbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="y13wbxbbm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:pygame" {...props}></Icon>
