<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yqi4z0t2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqi4z0t2n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tags-chevron-left-filled" {...props}></Icon>
