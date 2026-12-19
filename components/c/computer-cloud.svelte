<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdt10lbgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdt10lbgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-cloud" {...props}></Icon>
