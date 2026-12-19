<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rm8poyb5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="rm8poyb5n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:umami" {...props}></Icon>
