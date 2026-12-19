<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skfgplbdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skfgplbdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-none" {...props}></Icon>
