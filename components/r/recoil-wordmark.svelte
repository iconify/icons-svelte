<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w9dx08bas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="w9dx08bas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:recoil-wordmark" {...props}></Icon>
