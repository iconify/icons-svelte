<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2j2t_b4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="i2j2t_b4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:firefox-wordmark" {...props}></Icon>
