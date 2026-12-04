<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m8_an7bwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="m8_an7bwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:backstage-wordmark" {...props}></Icon>
