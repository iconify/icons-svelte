<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xr7ocv-go.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xr7ocv-go"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-crack" {...props}></Icon>
