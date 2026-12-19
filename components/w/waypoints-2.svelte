<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m2st6cb-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m2st6cb-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:waypoints-2" {...props}></Icon>
