<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fa6fxlbqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="fa6fxlbqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:azureopenai" {...props}></Icon>
