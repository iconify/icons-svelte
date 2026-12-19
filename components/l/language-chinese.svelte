<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/losl-yb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="losl-yb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:language-chinese" {...props}></Icon>
