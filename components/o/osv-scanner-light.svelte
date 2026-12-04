<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zpsytxbwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="zpsytxbwm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:osv-scanner-light" {...props}></Icon>
