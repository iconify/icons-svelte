<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ltta4_bbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ltta4_bbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:paper-simple" {...props}></Icon>
