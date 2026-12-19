<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uiq-bsbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uiq-bsbrq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-ccw" {...props}></Icon>
