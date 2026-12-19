<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj9cul0xg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lj9cul0xg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-boxplot" {...props}></Icon>
