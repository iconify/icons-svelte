<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dxrxux03s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dxrxux03s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-circle-cw" {...props}></Icon>
