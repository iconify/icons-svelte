<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e171_pfxq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e171_pfxq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:paint-roller" {...props}></Icon>
