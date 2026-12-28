<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bm6_e_bxc.css';
import '../../css/d/dyag8u0fr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="bm6_e_bxc"/><path class="dyag8u0fr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:apachesolr-wordmark" {...props}></Icon>
