<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h9so5-n-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h9so5-n-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:globe-stand-3" {...props}></Icon>
