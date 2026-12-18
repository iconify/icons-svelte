<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfrly0r6j.css';
import '../../css/q/qz37xcc-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfrly0r6j"/><path clip-rule="evenodd" class="qz37xcc-j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lightning-thunder-electric-on-duo-solid" {...props}></Icon>
