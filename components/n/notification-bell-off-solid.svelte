<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rgr9d4bfg.css';
import '../../css/t/tapschbct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rgr9d4bfg"/><path class="tapschbct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-off-solid" {...props}></Icon>
