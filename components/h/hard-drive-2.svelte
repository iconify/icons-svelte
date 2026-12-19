<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c_x8gdzbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c_x8gdzbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hard-drive-2" {...props}></Icon>
