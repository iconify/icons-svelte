<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vn-2h7_fm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vn-2h7_fm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:package-2" {...props}></Icon>
