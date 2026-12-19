<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ptdyg-bxm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ptdyg-bxm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:reset" {...props}></Icon>
