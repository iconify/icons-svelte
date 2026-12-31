<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr6z41mrt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="zr6z41mrt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:unison-wordmark" {...props}></Icon>
