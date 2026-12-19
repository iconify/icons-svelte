<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze-puh3ir.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ze-puh3ir"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:starburst-up" {...props}></Icon>
