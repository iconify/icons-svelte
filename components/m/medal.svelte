<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he11rlcpn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="he11rlcpn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:medal" {...props}></Icon>
