<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pd9i4_c-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pd9i4_c-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-share" {...props}></Icon>
