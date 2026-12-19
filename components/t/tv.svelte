<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q3smyboco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q3smyboco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tv" {...props}></Icon>
