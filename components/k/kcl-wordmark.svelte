<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hjhp13j-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="hjhp13j-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:kcl-wordmark" {...props}></Icon>
