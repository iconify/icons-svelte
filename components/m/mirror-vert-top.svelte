<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m24vb974d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m24vb974d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mirror-vert-top" {...props}></Icon>
