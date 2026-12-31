<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u4xp8bcrg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="u4xp8bcrg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:recoil" {...props}></Icon>
