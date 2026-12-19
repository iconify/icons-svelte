<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jrty6sbto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="jrty6sbto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:falco" {...props}></Icon>
