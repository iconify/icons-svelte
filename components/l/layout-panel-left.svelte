<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sy_j-n15h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sy_j-n15h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-panel-left" {...props}></Icon>
