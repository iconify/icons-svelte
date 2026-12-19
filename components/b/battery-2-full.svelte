<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_cav6b_h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_cav6b_h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-full" {...props}></Icon>
