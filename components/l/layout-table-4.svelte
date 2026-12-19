<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eg-d89b0d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eg-d89b0d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-table-4" {...props}></Icon>
