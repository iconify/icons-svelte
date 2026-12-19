<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cnd_lbcwi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cnd_lbcwi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-up-right-down-left" {...props}></Icon>
