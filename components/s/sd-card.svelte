<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wj-ne3bzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wj-ne3bzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sd-card" {...props}></Icon>
