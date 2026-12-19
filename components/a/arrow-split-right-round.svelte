<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uegg2-bkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uegg2-bkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-right-round" {...props}></Icon>
