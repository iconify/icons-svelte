<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osoxylbkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="osoxylbkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:linux-mint-solid" {...props}></Icon>
