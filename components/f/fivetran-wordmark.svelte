<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p3pb25b4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="p3pb25b4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:fivetran-wordmark" {...props}></Icon>
