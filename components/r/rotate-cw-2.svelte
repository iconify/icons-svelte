<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/toxi_cqzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="toxi_cqzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-cw-2" {...props}></Icon>
