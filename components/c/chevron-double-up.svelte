<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uc4zjpbnq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uc4zjpbnq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up" {...props}></Icon>
