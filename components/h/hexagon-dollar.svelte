<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gxe0s3ssd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gxe0s3ssd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-dollar" {...props}></Icon>
