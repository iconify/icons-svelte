<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqx9tabiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqx9tabiq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:fork-knife" {...props}></Icon>
