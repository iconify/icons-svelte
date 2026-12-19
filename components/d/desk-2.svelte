<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xf9rryb_k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xf9rryb_k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:desk-2" {...props}></Icon>
