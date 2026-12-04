<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ext2cdbah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ext2cdbah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:haproxy" {...props}></Icon>
