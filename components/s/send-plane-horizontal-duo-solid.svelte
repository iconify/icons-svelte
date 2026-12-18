<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n6j10ty6m.css';
import '../../css/s/sqh2ljbau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n6j10ty6m"/><path class="sqh2ljbau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:send-plane-horizontal-duo-solid" {...props}></Icon>
