<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxbsrc3if.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxbsrc3if"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-user" {...props}></Icon>
