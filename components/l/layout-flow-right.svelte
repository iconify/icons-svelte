<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_ydp1bjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_ydp1bjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-flow-right" {...props}></Icon>
