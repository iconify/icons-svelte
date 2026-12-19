<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m6hc6xmyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m6hc6xmyf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-shield" {...props}></Icon>
