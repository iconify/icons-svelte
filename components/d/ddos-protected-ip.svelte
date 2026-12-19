<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/em_q6cb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="em_q6cb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ddos-protected-ip" {...props}></Icon>
