<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vza1-ac4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vza1-ac4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-insert-column-after" {...props}></Icon>
