<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9aup2kgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9aup2kgd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-pulse" {...props}></Icon>
