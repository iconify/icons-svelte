<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xxq4hbwpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xxq4hbwpt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-asterisk-corner" {...props}></Icon>
