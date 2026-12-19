<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sl72p_rke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sl72p_rke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:analytics" {...props}></Icon>
