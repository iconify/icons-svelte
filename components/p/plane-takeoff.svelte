<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oemgx0y9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oemgx0y9e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:plane-takeoff" {...props}></Icon>
