<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/knbsqqo4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="knbsqqo4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-pulse" {...props}></Icon>
