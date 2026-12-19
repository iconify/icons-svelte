<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b--305hyd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b--305hyd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-dashboard-2" {...props}></Icon>
