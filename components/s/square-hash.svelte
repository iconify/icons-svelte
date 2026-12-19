<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmy30ibdx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmy30ibdx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-hash" {...props}></Icon>
