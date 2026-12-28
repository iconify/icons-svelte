<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z82h_106f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="z82h_106f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:discordpy" {...props}></Icon>
