<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/grs9mk8-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="grs9mk8-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ticket-percent" {...props}></Icon>
