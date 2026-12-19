<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ikma22j0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ikma22j0n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-search" {...props}></Icon>
