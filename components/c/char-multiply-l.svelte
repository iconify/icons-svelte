<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oikhpnb6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oikhpnb6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-multiply-l" {...props}></Icon>
