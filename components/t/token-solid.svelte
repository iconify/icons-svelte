<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xoyg0lbiu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xoyg0lbiu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:token-solid" {...props}></Icon>
