<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9iyynryw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="y9iyynryw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-looking-glass-light" {...props}></Icon>
