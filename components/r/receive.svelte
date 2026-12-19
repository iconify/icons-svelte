<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnacij90i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnacij90i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:receive" {...props}></Icon>
