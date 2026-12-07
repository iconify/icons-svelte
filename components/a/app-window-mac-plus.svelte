<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ht8i-2ban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ht8i-2ban"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:app-window-mac-plus" {...props}></Icon>
