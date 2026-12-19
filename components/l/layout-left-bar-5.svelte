<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_e62y_xj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_e62y_xj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-left-bar-5" {...props}></Icon>
