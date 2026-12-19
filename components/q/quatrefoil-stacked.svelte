<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ocvmhx1sn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ocvmhx1sn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-stacked" {...props}></Icon>
