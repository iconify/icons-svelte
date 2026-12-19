<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwz6b_-ck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwz6b_-ck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:avatar-woman-2" {...props}></Icon>
