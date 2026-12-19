<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kd9k7xbuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kd9k7xbuy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-keep-up-right" {...props}></Icon>
