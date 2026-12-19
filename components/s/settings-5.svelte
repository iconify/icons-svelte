<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vpkt5mkfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vpkt5mkfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:settings-5" {...props}></Icon>
