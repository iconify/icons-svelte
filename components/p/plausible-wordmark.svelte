<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/va42xccxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="va42xccxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:plausible-wordmark" {...props}></Icon>
