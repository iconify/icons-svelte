<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/smgnz0owp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="smgnz0owp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:tailscale-wordmark" {...props}></Icon>
