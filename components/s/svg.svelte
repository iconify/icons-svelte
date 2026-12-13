<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzre11bxz.css';
import '../../css/r/r-uujmb0k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="jzre11bxz"/><path class="r-uujmb0k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:svg" {...props}></Icon>
