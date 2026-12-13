<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzc9_o1rh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="hzc9_o1rh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:cubase-wordmark" {...props}></Icon>
