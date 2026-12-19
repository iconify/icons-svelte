<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cpg1m2bwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cpg1m2bwx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-arrow-down" {...props}></Icon>
