<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m5954g-hr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m5954g-hr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-plus-corner" {...props}></Icon>
